# Aggregators
* Implement Lucene Leaf collectors
* Can be either a bucket or metric aggregators
* Implements a method to build InternalAggregations

## Bucket aggregators
* Will have nested aggregators, of either Bucket or Metric type
* Implements aggregators such as DateHistogram, Terms, etc.

> ℹ️ OpenSearch: See `BucketsAggregator`, `DateRangeHistogramAggregator`
>  
> ℹ️ Solr: See `FacetRange`, `FacetFieldMerger` / `FacetRangeMerger`

## Metric aggregators
* Cannot have nested aggregators
* Always at least one present in every aggregation request (defaults to CountAggregator)
* Can have sibling metric aggregators, such as requesting the count and sum of a field in one query

> ℹ️ OpenSearch: See `AverageAggregator`, `ValueCountAggregator`
>
> ℹ️ Solr: See `AvgAgg` - note that Solr combines the previously defined concepts of Aggregator and InternalAggregation into a single class

# InternalAggregations
* Specific internal aggregations extend this base class (ie, InternalCountAggregation, InternalAvgAggregation, etc)
* Each sub class implements a reduce method that can take multiple instances of itself and return a single merged instance
* Each sub class implements a finalize method that returns the actual result. In the example of InternalAvgAggregation, it may internally track count and sum but the finalized method would return the actual average result
* Can be infinitely merged until finalized - this allows for merging chunk results, then merging shard results before finalizing in the query layer

> ℹ️ OpenSearch: See `InternalAggregation`, `InternalAvg`
>
> ℹ️ Solr: See `AvgAgg` - note that Solr combines the previously defined concepts of Aggregator and InternalAggregation into a single class. Also see `FacetMerger`.

# Request/Response

```mermaid
sequenceDiagram;
  participant esApi as EsApi
  participant searchHandler as SearchHandler 
  participant shardHandler as ShardHandler
  participant chunkManager as ChunkManager
  participant logsearcher as LogSearcherImpl

  esApi->>searchHandler: parseRequest(String)
  activate searchHandler
  searchHandler->>shardHandler: handleRequest(SearchRequest)
  activate shardHandler
  loop n shards
  shardHandler->>chunkManager: submit(InternalRequest)
  activate chunkManager
  loop n chunks
  chunkManager->>logsearcher: query(InternalRequest)
  activate logsearcher
  logsearcher-->>chunkManager: InternalResponse
  deactivate logsearcher
  end
  chunkManager-->>shardHandler: InternalResponse
  deactivate chunkManager
  end
  shardHandler-->>searchHandler: InternalResponse
  deactivate shardHandler
  searchHandler-->>esApi: InternalResponse
  deactivate searchHandler
```

## SearchRequest
* Top level search request as provided to the query node
* Contains all original query information, as well as the requested aggregations
* Will eventually be accessible via a GRPC api

> ℹ️ Solr: See `SolrQueryRequest`, `SearchHandler.handleRequestBody()`

## SearchResponse
* Top level search response as returned by the query node for a user query
* Will eventually be accessible via a GRPC api

> ℹ️ Solr: See `SolrQueryResponse`

## InternalRequest
* Search request as provided to Shard/Chunk/LogSearcher
* May have additional information amended while passing along from query to index/cache to individual chunk
* Can be represented via a GRPC api

> ℹ️ OpenSearch: See `SearchContext`, `QueryPhase.execute()`
>
> ℹ️ Solr: See `ShardRequest`

## InternalResponse
* Response type returned from the LogSearcher/Chunk/Shard
* Contains the query results, InternalAggreagtion objects
* Can be represented via a GRPC api

> ℹ️ OpenSearch: See `SearchContext.queryResults()`, `QuerySearchResult`
>
> ℹ️ Solr: See `ShardResponse`
