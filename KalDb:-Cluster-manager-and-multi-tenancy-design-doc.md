# KalDb: Cluster manager and multi-tenancy design.

### Status: In review.


KalDb contains multiple components that should successfully interact to for successfully index and query the log data. This document describes the metadata and cluster management operations needed to orchestrate the indexing, storing and serving the log data. 

# Metadata types (Summary)

|Metadata type	|Notes	|Node type	|Updatable	|
|---	|---	|---	|---	|
|Service	|Contains the name of the service and a list of partitions associated with it.	|Persistent	|Yes	|
|Snapshot	|Contains the data about the snapshot like service name, name, blob store path, start time, end time of the data in it.	|Persisent	|No	|
|Replica	|Replica metadata is assigned to a cache node. It contains a pointer to the snapshot being served and the status of the snapshot.	|Persistent	|No	|
|CacheNode	|Contains the name of the cache node and it's status. A cache node contains the following states depicting it's life cycle: Unknown, Free (for assignment), Assigned (assigned a replica), Loading (loading data from S3), Live (available for query), Evict (evict the assigned replica), Evicting (evicting the data from cache). |Ephemeral	|Yes	|
|Partition	|Contains partition information. Each partition has a name, partitionid and a kafka topic and partition id.	|Persistent	|Yes	|
|RecoveryTask	|A metdata node indicating a recovery task. The recovery task contains the following info: kafka partition id, startOffset and end offset.	|Persistent	|No	|
|RecoveryNode	|Recovery node metadata will a name and a status. The status can be one of the following: Unknown, Free, Assigned, Recovering, Free.	|Ephemeral	|No	|
|Search	|SearchMetadata consists of a snapshot name and a url serving the snapshot.	|Ephemeral	|No	|

# Cluster manager components (Summary)

The following components are in cluster manager to orchestrate these operations:

|Compoent	|Purpose	|Runs when	|
|---	|---	|---	|
|Replica creator	|Creates replicas out of snapshots for assignment.	|Change in snapshots metadata.	|
|CacheAssigner	|Assigns [replicas to cache nodes](https://slack.quip.com/8cy6A3izjoUp/KalDb-Cluster-management-multi-tenancy-and-metadata-design#WGFACAfYTUR).	|Change in replica metadata or cache node metadata.	|
|CacheEvictor	|Evicts replicas from cache.	|Runs periodically.	|
|RecoveryTaskAssigner	|Assigns recovery tasks to recovery nodes.	|Change in recovery tasks.	|
|Snapshot manager	|Manages snapshot metadata and deletes older snapshot data from S3.	|Runs periodically.	|
|Restore manager	|Restores older indices by creating replicas.	|Runs on demand when an external request is placed.	|
|Node Monitor	|Monitors the state of metadata nodes. Identify cache nodes stuck in a specific state, recovery nodes stuck in a specific state, invalid snapshot metadata etc..	|Runs periodically.	|
|PartitionAllocator	|Allocates partitions to indexers and ensures multi-tenancy.	|Runs on demand when a new services are added to the cluster.	|

# **Indexer life cycle.**

An indexer is responsible for reliably indexing the data and uploading the result into S3. It is also responsible for serving reads for recent data. 

### **Picking an index offset**

Every indexer has an id that is assigned a partition. When an indexer starts indexing the data, it looks at the most recent snapshot published by the current indexer. If that offset-current head < N, it starts indexing at that that offset. Otherwise, the indexer would create a recovery task for that partition from the last indexed offset to current head and start indexing the current partition from the current head. 

### Indexer Snapshot and search metadata management

The indexer manages the data it owns as a list of chunks. Each chunk contains the data for a certain period of time or size. The indexer has one active chunk that gets the writes and the remaining chunks are read only chunks. Once a chunk is full (met the size of time requirement for a chunk), the indexer uploads the data to S3 and publishes a snapshot metadata, and after a configurable amount of time deletes the read-only snapshot from indexer since it would be served by the cache instance. In future, if needed we can add additional checks to ensure that the snapshot is being served by another node before it’s deleted from the indexer.

The process described above describes the data write path but not the read path.

Every time an indexer creates a new chunk it also creates an active snapshot metadata. The active snapshot metadata contains the creation time of the current chunk, an empty blob store path and an infinite end time. In addition, the indexer also publishes a search metadata node for the indexer so this indexer can be found by the query nodes for the active snapshot. When a chunk is no longer active and the chunk is uploaded to S3, the indexer creates a search metadata node with the updated snapshot metadata and deletes the active snapshot and the active search metadata node. The cache assignment protocol assigns the snapshot to the cache node.

# Recovery task protocol

* If the indexer is too far behind from the current head, the indexer would create a ***RecoveryTask*** node in ZK.
* A pool of ***RecoveryNode*** are waiting for an assignment in *Free* state.
* Cluster manager assigns a recovery task to the recovery node and sets it to *Assigned* state. 
* On a notification, the recovery node looks at its assigned task, sets its state to ***Recovering***. Then the *RecoveryNode* starts indexing the data. 
* Once the recovery task is complete, the ***RecoveryNode*** sets its state to Free and removes the recovery task.
    * Should we add an additional state to the state machine, where the node sets its state to complete and the cluster manager removes the node? We can do this, but this will add an additional step to  the recovery process.

### Monitoring

Recovery task validator process monitors the recovery node status. If a recovery node is stuck in Assigned or in Recovering for a long time, page someone.

# Search protocol.

### **Search request path**

For every search request:

* Identify the partitions for that service in the time range.
* Identify the snapshots generated by those partitions in that time range. If a live and non-live snapshot exists, prefer non-live snapshot.
* Query the search nodes for the matched snapshots and get their URLs.
* Query the URLs, merge their results and return the response to the user.

# Cache assignment protocol

### Replica creation

**Why replicas:** Instead of assigning the snapshots directly to nodes, we create a replica for each snapshot and assign them to the cache layer.  This level of indirection helps us to setup 0 or more replicas of a snapshot. Further, it also helps us add different kind of snapshot assignment like restore snapshots etc..

The replica creation manager listens for changes to snapshot metadata. When ever there is a change in snapshot metadata, the replica creation manager runs and creates replicas for the snapshots with missing replicas per the replica creation policy.

Since multiple snapshots can be published on the hour by several indexer nodes, running replica creation logic for each snapshot modification may be in-efficient. For more efficient operation, the replica creation task waits a small amount of time (a few seconds) after a notification is fired before it performs an assignment.

### Replica assignment to cache nodes.

* Replica assignment operation runs on a cache metadata change or a replica metadata change. 
    * Cache metadata change since the number of cache nodes has changed. 
    * Number of replica metadata nodes has changed. 
    * *Note: our cache listening strategy may need to change since we also fire an alert on cache node data change.*
* On such a notification, we first identify all the unassigned replicas and a list of free cache nodes.
* Assign the unassigned replicas to the ***CacheNode*** whose status is *Free*. If there are not enough cache nodes to assign to replicas, prioritize assigning the freshest replicas first since those nodes are more likely to be searched. Also, fire an alert if there is insufficient cache pool capacity.
* To assign a replica to a cache node, we update the CacheNode’s status field to *Assigned* status with the name of the replica assigned to it.
* Every CacheNode is also watching changes to the node. So, once a CacheNode see’s that a replica is assigned, it updates it’s status to *Loading* and starts downloading the snapshot from S3.
* Once the cache node downloaded the data from S3, initialized the Chunk and the data is ready for serving, the CacheNode sets it’s status to *Live*. Once the cache node’s status is *Live*, that data is available for query. 
* Once a cache node is Live it also publishes a search metadata node allowing the cache node to be searched.
* If the cache node dies at point in this lifecycle, since CacheNode is ephemeral, a new cache assignment operation will be started all over again by the cluster manager for the replica assigned to this cache node.


**Monitoring**

* Monitor for insufficient cache pool.
* Cache nodes stuck in assignment issues. We need to monitor those nodes depending on the timestamp of the last updated cache node status and take a corrective action.
* Monitor Zombie replicas: A cache node is assigned a non-existent replica. Identify those situations and mark that cache node as free.

### Cache eviction

* Cache eviction process is responsible for evicting the replicas from the cache when they have aged out. This process runs periodically on the cluster manager.
* During each run, the cache eviction process identifies the expired replicas. An expired replica is one which is created prior to N hours before current time.
* Once the expired replicas are identified, we then identify expired cache nodes i.e, the cache nodes still serving the expired replicas.
* Once the expired cache nodes are identified, set their status to evict so the cache nodes can start the eviction process.
* Once the cache node notices that its status is set to Evict, it set it’s state to Evicting and start the process of evicting the replica node. First it will delete the search metadata node so it doesn’t get any further search requests. Then it deletes any local data and metadata for the snapshot in the cache node. Once the eviction is complete, the cache node sets its status as free.
* The cluster manager also runs a replica cleaner step as part of every run to identify replicas that are un-assigned and expired. Once such replicas are identified, they are deleted from the replica metadata store since they no longer will be assigned.

### Cache node lifecycle.

A cache node contains the following states depicting it's life cycle: Unknown, Free (for assignment), Assigned (assigned a replica), Loading (loading data from S3), Live (available for query), Evict (evict the assigned replica), Evicting (evicting the data from cache). 

# Cache Restore protocol

### **Why cache restore?**

A majority of the time older snapshot metadata is never accessed. So, we only cache only the last N days of data proactively on the cache tier. Data older than N days remains on S3. To search data older than N days we have a the following options:

1. On demand: 
    1. Search older data by spinning off an AWS lambda task.
    2. Allocate additional capacity on the cache tier on demand, load the cache nodes there and serve the queries.
2. Pre-allocated capacity:
    1. Pre-allocate capacity on cache node to search older data.
    2. Only load older cache data on demand into a small reserved pool of cache nodes.

We should explore the on-demand proposals more in a separate design doc. This document explores the pre-allocated capacity bits since they are easier to build in the current design. The simplest option is to pre-allocate the capacity(option 2a) in the cache nodes for older data. However, since most queries only search for the last N days of data, pre-allocating capacity for all of older data would be wasteful. Since most of the services won’t be searching for older data and they are less likely to do it at the same time, a better policy(option 2b) may be one where we reserve some capacity in cache nodes for older data. Whenever a service requests a search for older data, we can load this data in this reserve pool for a short amount of time. In this doc, we will explore option 2b more.

### Cache restore assignment protocol

* When ever a user searches for data older than N days, the query service requests the cluster manager to load those snapshots on demand also called restore those snapshots.
* Once such a request is received, the cluster manager queues a task to restore those snapshots.
* The restore assigner thread, takes all the request and creates replicas for those snapshots. These *restore replicas*, differ from regular replicas in that the restore flag is set to true on these replicas to indicate that these are restored replicas.
* The replica creation kicks off the replica assignment process in the cluster manager. The replica assignment process is identical to the replica assignment process described earlier. However, instead of allocating capacity in the free pool of cache nodes, we will allocate these replicas in the pool of cache nodes reserved for restoration. To keep it simple, the cluster manager reserves a certain percentage of cache node slots for restore.
* Once a restore replica is assigned to a cache node, the cache nodes goes through its life cycle actions including eviction.

### Restored replica eviction protocol

* The restored replica eviction protocol is identical to the cache eviction protocol with one difference. While the cache nodes are evicted when they are no longer fresh (older than N days), the restored replicas are evicted after N hours since they are loaded. Other than the eviction time, the remaining processes are identical.

# Snapshot cleaner protocol.

* Every indexer publishes a snapshot with the snapshot the creation time of the snapshot and a URL of the snapshot metadata.
* The cluster manager periodically runs a background job that identifies the snapshots that are out of the retention period (can vary by service) and cleans them up.
    * Eviction: During the cleanup process, the snapshot manager will first evict any assigned snapshots that are outside the retention period.
    * Snapshot metadata deletion: Once a snapshot is outside retention and not assigned, we delete the replicas and any associated snapshot metadata. Then we will also delete the data in the S3 URL.
* S3 reconciliation: The S3 cleaner process will periodically reconcile the snapshot metadata URLs with S3 data and report any missing data as a a metric to the user. If extra data exists on S3, it will also delete that data.   
* For safe operation, the snapshot cleaner will buffer the retention period by a few more additional hours so we can be sure that those snapshots are not being searched for.

# Multi-tenancy

To implement multi-tenancy in KalDb, we want to provide isolation between different customers of the data. Usually such isolation is provided by setting up multiple clusters. However, at scale there is a lot of management overhead to setup and maintain multiple clusters. So, this multi-tenancy plan aims to eliminate most of the effort.

The most general use case of multi-tenancy is capacity isolation. The most common form of capacity isolation is to separate a large customer query from slowing down or limits the small customer query. 

To address this, we will allocate dedicated kafka partitions to a dataset. Since a kafka partition can go offline or be unavailable, each dataset will be allocated a minimum of 3 partitions. If one of the partition goes offline, we can write the data to 2 other partitions. Since each partition is only indexed by 1 indexer and since we would only query those partitions for that dataset, any read or write hot spotting or instability caused will be limited to only those indexers and cache nodes.

We can also leverage this feature to do better capacity management. Each partition is assigned a specific amount of capacity. So, when a partition is being assigned to a user, we can allocate as many *requested rate/partition capacity,* to that use case. If a service’s capacity is smaller than 1 partition, we can allocate multiple services to the same partition.

### Service capacity allocator 

* A new request arrives requesting a specific capacity for a service on the cluster.
* Each kafka partition is allocated a specific capacity in the cluster. 
* The first step is to identify partitions that have free capacity. The steps for this are:
    * Identify a list of partitions and their capacities from Partition metadata.
    * Calculate the allocated capacity per partition. 
    * The partitions whose allocation is less than X are considered free partitions.
* For fault tolerance, we allocate the capacity for the service across 3 partitions. 
    * If the requested rate is X and X is less than 3 times the capacity of a partition, we allocate X/3 rate on each partition. 
    * If the requested ingest rate is over 3 times the capacity of an individual partition, then we always allocate dedicated partitions for that service.
    * A few more basic ideas when allocating partitions: 
        * Overall try to locate as few services per partition as possible to reduce variability.
        * Have a pool of partitions for smaller services separate from other services so we can address variability better.
        * If a partition has a failure domain field specified, the partitions picked should be across different failure domains.
* Once the partitions are picked, we create a service metadata for that service and list of partitions attached to them. Each partition will have a start and end date on them during which they are active. During creation, the start date will be current time and end date will be infinity. Only the partitions with an end date of infinity are valid partitions for a topic at a given time period.

### Service capacity de-allocation

* If a service needs to be de-allocated, we will take all of the partitions for the service and mark the end date of on their partition metadata as the current time + delay (to account for the delay for changes to be picked up all the components in the system). 
* Once the new metadata is set, this information will be picked up by the query nodes and the pre-processor nodes.

### Service capacity upgrade.

* If the capacity change is small and the current partitions can accommodate it, we can increase the limits on the current partitions and that would be enough.
* If that’s not possible, we will run a de-allocation step and re-allocate capacity the service to it. However, instead of doing these as 2 distinct steps, we do these changes in the same step. So, there is one change to the ZK metadata and there is no break in continuity for indexing and the query nodes.

### Rate limiter

The rate limiter on the pre-processor ensures that we only write the allocated amount of data to each partition in the kafka topic. 
