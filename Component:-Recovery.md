The KalDB recovery nodes are responsible for back-filling data when the indexers make a determination to skip to the 
current HEAD of the Kafka topic. A recovery task will be created by the indexer, and then the manager will assign this
task to individual recovery nodes. Recovery nodes do not serve data, and are tuned to quickly index and upload the 
missing data, so that they can be served by cache nodes.

## System design
A recovery node indexes the data in the Kafka partition from fixed offsets, such as when an indexer is significantly 
behind. This indexer type is typically used to handle log volume spikes.

### Recovery task protocol
* If the indexer is too far behind from the current head, the indexer would create a ***RecoveryTask*** node in ZK.
* A pool of ***RecoveryNode*** are waiting for an assignment in *Free* state.
* Cluster manager assigns a recovery task to the recovery node and sets it to *Assigned* state.
* On a notification, the recovery node looks at its assigned task, sets its state to ***Recovering***. Then the *RecoveryNode* starts indexing the data.
* Once the recovery task is complete, the ***RecoveryNode*** sets its state to Free and removes the recovery task.
    * Should we add an additional state to the state machine, where the node sets its state to complete and the cluster manager removes the node? We can do this, but this will add an additional step to  the recovery process.

## Basic operation
### Build & deploy
Recovery nodes should be enrolled in an auto-scaling Kubernetes policy, and make use of the CPU utilization to inform scaling
decisions. At least one recovery node must be provisioned at all times, so the cluster can perform scaling as necessary.
The recovery nodes can be increased or decreased in size, and if they are restarted any work-in-progress will be
re-assigned to another node. The recommended CPU utilization to scale on is approximately > 10%.

## Recommended alerts

### Cached recovery tasks size alert
This indicates that too many pending recovery tasks exists in the queue, see 
[Large amount of pending recovery tasks](#large-amount-of-pending-recovery-tasks). Scaling the recovery node count 
would be the quickest way to resolve this, followed by understanding what caused the unexpected increase in tasks.

```
sum by (kaldb_cluster_name)(cached_recovery_tasks_size{pod=~"kaldb.+traces.+"})
```

## Troubleshooting

### Large amount of pending recovery tasks
Recovery tasks should generally not exceed the count of indexer nodes. In normal operation every deploy would be 
expected to create on-average one task per indexer, and this should recover quickly (target being under an hour). If 
multiple deploys are performed, recovery nodes are failing to process tasks, or indexers are in a reboot loop this can 
cause recovery tasks to build up in excess of the count of indexers. 

### Recovery tasks taking a long time
If recovery tasks are taking an abnormally long time (~> 30 min) this is indicative of a few potential issues. The 
uploads to S3 may be slow, the recovery tasks may have been created with too large, or disk I/O may be impacted.
