### Table of contents
- [Roadmap](https://github.com/slackhq/astra/wiki/Roadmap)
- [Onboarding](https://github.com/slackhq/astra/wiki/Onboarding)
- Components
  - [Preprocessor](https://github.com/slackhq/astra/wiki/Component:-Preprocessor)
  - [Indexer](https://github.com/slackhq/astra/wiki/Component:-Indexer)
  - [Cache](https://github.com/slackhq/astra/wiki/Component:-Cache)
  - [Manager](https://github.com/slackhq/astra/wiki/Component:-Manager)
  - [Query](https://github.com/slackhq/astra/wiki/Component:-Query)
  - [Recovery](https://github.com/slackhq/astra/wiki/Component:-Recovery)
- Dependencies
  - [Zookeeper](https://github.com/slackhq/astra/wiki/Zookeeper)
- Architecture
  - [Aggregators](https://github.com/slackhq/astra/wiki/Aggregators)


### System overview
Astra is a Lucene based, cloud native log store build using the [Aggregator/Leaf/Tailer architecture](https://rockset.com/blog/aggregator-leaf-tailer-an-architecture-for-live-analytics-on-event-streams/).
This cloud-native architecture allows us to separate the compute from durability and storage. The durability of 
un-indexed data is provided by Kafka, and the storage for indexed data is provided by S3.

Since Astra indexers are stateless, we can dynamically scale up indexer nodes during peak hours to guarantee real-time 
ingestion of logs. We are able to scale down trivially as well because of this property. This helps us tackle the peak
ingestion problem. Further, during peak ingest we would also like to prioritize ingesting fresh logs over older logs, 
since fresh logs provide us a real time view into the current state of the system which is essential to evaluate if a 
fix is having the desired impact or not.

```mermaid
flowchart TD
  subgraph ingest
    http{{http}}
    kafka1{{kafka}}
  end
preprocessor
ingest --> preprocessor
preprocessor --> kafka2
kafka2{{kafka}}
kafka2 --> indexer
kafka2 --> recovery
indexer --> s3
manager
manager <-.-> zk
indexer <-.-> zk
cache <-.-> zk
recovery <-.-> zk
preprocessor <-.-> zk
query <-.-> zk
zk[(zk)]
grafana -- astra-query.internal --> query
query
query --> cache
query --> indexer
cache
s3 --> cache
recovery
recovery --> s3
s3{{s3}}
```