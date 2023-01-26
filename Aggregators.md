# Aggregators
* Implement Lucene Leaf collectors
* Can be either a bucket or metric aggregators
* Implement a method to build InternalAggregations

## Bucket aggregators
* Will have nested aggregators, of either Bucket or Metric type
* Implements aggregators such as DateHistogram, Terms, etc.

## Metric aggregators
* Cannot have nested aggregators
* Always at least one present in every aggregation request (defaults to CountAggregator)
* Can have sibling metric aggregators, such as requesting the count and sum of a field in one query

# InternalAggregations
* Specific internal aggregations extend this base class (ie, InternalCountAggregation, InternalAvgAggregation, etc)
* Each sub class implements a reduce method that can take multiple instances of itself and return a single merged instance
* Each sub class implements a finalize method that returns the actual result. In the example of InternalAvgAggregation, it may internally track count and sum but the finalized method would return the actual average result

# SearchRequest
* Top level search request as provided to the query node
* Contains all original query information, as well as the requested aggregations

# SearchResponse
* Top level search response as returned by the query node for a user query

# InternalRequest
* Search request as provided to Shard/Chunk/LogSearcher
* May have additional information amended while passing along from query to index/cache to individual chunk
* Can be represented via a GRPC api

# InternalResponse
* Response type returned from the LogSearcher/Chunk/Shard
* Contains the query results, InternalAggreagtion objects
