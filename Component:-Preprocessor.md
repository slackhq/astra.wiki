The KalDB preprocessor nodes are responsible for consuming from an upstream (kafka/http ingest) and sending 
appropriately formatted messages to the indexers. The preprocessors apply rate-limiting and service assignments, as 
well as ensuring the messages sent to the indexers are all the same message format.

## System design
The preprocessor is a component which reads the incoming logs and prepare the logs for ingestion. It performs the 
following functions:

* Ensure logs are well-formed and valid - including data validation checks for data types and timestamps
* Apply any per-service rate limits on logs
* Format the logs to be ready for indexing
* Partition the logs into specific partitions in Kafka so they can be consumed by the indexers

## Basic operation
### Build & deploy
The preprocessor nodes can be deployed quickly, increasing or decreasing in size as needed to accommodate upstream 
throughput. Long term this component will likely be set to autoscale.

### Adding capacity
Capacity can be added to the preprocessors by increasing their count, and load will automatically be distributed 
across the instances. When increasing the instance count you will need to also increase an ENV variable
`PREPROCESSOR_INSTANCE_COUNT`, as that is used when calculating the per-instance scaled throughput.  

> ⚠️ Make sure the PREPROCESSOR_INSTANCE_COUNT matches the replica count
```
  replicas: 2
  environment:
    PREPROCESSOR_INSTANCE_COUNT: 2
```
## Recommended alerts

### Preprocessor lag alert
The preprocessors are not able to keep up with the amount of messages visible on Kafka. See 
[Preprocessor lag](#preprocessor-lag) - the quickest way to resolve this would be to increase the preprocessor 
instance count as described in [Adding capacity](#adding-capacity).
```
max by (kaldb_cluster_name) (irate(kafka_consumer_fetch_manager_records_lag{kaldb_cluster_name="${cluster}", kaldb_component="preprocessor"}[5m]))
```

## Troubleshooting

### Incoming vs outgoing bytes difference
Small differences (~10%?) in the bytes between incoming and outgoing are not unexpected. This is due to the fact the 
preprocessors are not directly forwarding messages, but alter and may completely drop the source message.

### Preprocessor lag
If the preprocessors lag on Kafka consumption, additional instances may be needed (see 
[adding capacity](#adding-capacity)). Small increases in lag may occur during deploys, but should quickly resolve. This
capacity can easily be increased or decreased at any time, and is a low risk operation. 

### Messages or bytes dropped
In the event messages are incoming that exceed the configured service's downstream rate ,messages will be dropped 
randomly as the byte rate exceeds the limit. The service is configured with a small "warm-up" period to allow it to 
catch up after a deploy, but if the configured limit is close to the current incoming message volume messages may be 
briefly dropped during a deploy.
