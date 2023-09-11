The KalDB cache nodes are responsible for downloading chunks from S3, and serving these until the chunk expiration.
Cache nodes register a configurable amount of slots, and then the manager is responsible for handling assignments of
specific chunks to these slots,

## System design
These nodes are identical to indexer nodes except that these nodes download the chunks from S3 (instead of Kafka) 
and serve reads. The cache tier loads the Lucene indexes from S3 into the local disk the last day (configurable). 
We will have also have a spare pool of cache nodes that fetch chunks older than a day on-demand and evict them after a 
configurable duration.

## Basic operation
### Build & deploy
Cache nodes should be deployed as slowly as reasonably possible. This is due to the fact that a cache node going offline
needs to have its assignments picked up and downloaded by another cache node. If too many cache nodes are being 
restarted at once this can cause a temporary reduction in chunks served for queries, resulting in incomplete data.

> ⚠️ The cache nodes make significant use of Linux virtual memory via `mmap`. The default value is highly likely to be too low for most use cases, and should be increased per [Native memory allocation](#native-memory-allocation-mmap-failed).

### Adding capacity
Capacity can be safely added or reduced at any time. The manager will attempt to prioritize newer chunks in the event
the configured replica retention is higher than the available capacity. This would appear in operation if you configured
capacity for 24 hours, and noticed only the latest 12 hours were available.

This capacity can be seen by using the following prometheus query:
```
sum by (replicaset) (sum_over_time(replica_assign_available_capacity{kaldb_cluster_name="${cluster}",kaldb_component="manager"}[1m]) / count_over_time(replica_assign_available_capacity{kaldb_cluster_name="${cluster}",kaldb_component="manager"}[1m]))
```

## Recommended alerts

### Replica assignment capacity
This number indicates the available capacity of the cache nodes; positive is excess capacity, negative is shortage of
capacity. To resolve this add additional cache capacity per instructions in [Adding capacity](#adding-capacity), or 
reduce configured retention. Until this is resolved, results will be incomplete for queries.

```
sum by (replicaset) (sum_over_time(replica_assign_available_capacity{kaldb_cluster_name="traces",kaldb_component="manager"}[1m]) / count_over_time(replica_assign_available_capacity{kaldb_cluster_name="traces",kaldb_component="manager"}[1m]))
```

## Troubleshooting

### Native memory allocation (mmap) failed
This happens when a sufficiently large amount of cache slots are configured on a cache node. By default the linux kernel is configured with a limit of `65536` for the `vm.max_map_count`. Each cache slot on KalDB can consume several hundred mmap entries, which will eventually cause the JVM to crash with an error similar to the following:

```
# There is insufficient memory for the Java Runtime Environment to continue.
# Native memory allocation (mmap) failed to map 65536 bytes for committing reserved memory.
```

Increasing the kernel limit like the following will prevent this for most use cases:
```
sysctl -w vm.max_map_count=262144
```
To observe the current mmap limit:
```
sysctl vm.max_map_count
```
To monitor the currently consumed process mmap count, substitute the PID of the KalDB JVM into `[PROVIDE_KALDB_JAVA_PID_HERE]`. This will print the current consumed value every 5 seconds, along with the current timestamp.
```
while true; do cat /proc/[PROVIDE_KALDB_JAVA_PID_HERE]/maps | wc -l; date; sleep 5; done
```

### Chunk assignment or evictions failed
This indicates that the cache nodes are successfully receiving assignments, but are failing to download or evict and 
register with the cluster manager. This can be potentially caused by exceeding the configured timeout for an S3 
download, if the cache node is having difficulty communicating with Zookeeper, or there are issues with disk capacity.  

### High assignment duration
This normally indicates that chunks are taking a long time download from S3. This could be due to S3 performance 
issues, but would be more likely due to network saturation of the host, or unexpectedly large chunks.  
