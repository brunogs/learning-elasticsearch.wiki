# Elasticsearch

* Open source analytics and full-text search engine

* Data is stored as document

* Build on top apache lucene

* Logstash receive events for one or more sources, process events and send to elastic search or another stash

* X-pack - security, monitoring, reports, machine learning, graph, sql

* Beat - Metricbeat 

Kibana example: https://tinyurl.com/ya5p2234

Use Logstash to write events in elastic search ?


https://info.elastic.co/udemy-complete-guide-to-elasticsearch-v2.html?ultron=udemy&blade=cpl&hulk=web&gambit=guide-to-es2

https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html

https://www.elastic.co/guide/en/kibana/current/docker.html

```sh
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.4.2

docker pull docker.elastic.co/kibana/kibana:7.4.2
```


* Nodes store the data
* Clusters are group of nodes
* Documents are defined in json format
* The documentes are grouped in indexes


_cluster/health
_cat/nodes?v
_cat/inices?v




Shards
- Sharing split indices into small pieces
- Sharing increase the number of documents an index can store (so we can scale horizontally, more space, more throughput)
- An index defaults to having one shard
- Add couple of shards for large indices; otherwise use default settings

Replication
- Is configured in index level
- Create copies of shards to replica shards
- For critical systems we need to replicate twice or more
- Snapshots are used for daily backups and replication is for live data, to prevent failures
- Replica shards can server different search requests simultaneously (this increase the number of requests handled)
- 



https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-bulk.html


Mapping

Elasticsearch auto generate field mapping

String fields are mapped as Text and keyword (keyword is needed for exactly match and aggregations)

Core Data types
- Text (full text search, analysed)
- Keyword (structured data, used for filtering and aggregations)
- Numeric (long, float, int, double, short, byte, half_float, scaled_float)
- Date
- Boolean
- Binary (accepts a base64)
- Range (e.g. 10-20)
    - integer_range, float_range, long_range
- Object (json object)
- Array
- Geo-point
- Geo-shape (point, polygon, line string, multipoint etc)
- Specialized (
- Completion (provide auto-completion)
- Attachment

We can not change a mapping in a index. We need to remove a index and then create it again with the new mappings

Adding 


Analyses & Analyzers

N-gramj
 - break text into words when encountering certain characters and then emits N-grams of the specified length.

https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html

https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-lang-analyzer.html

https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-analyzers.html

￼￼

When a replica group receives a query it being the responsible to coordinate the query result, so it delegate the query for another shards and then combine all results.

Queries
Query context affects relevance in results; Filter context doesn’t

Term level queries are not analysed, just search for exactly value in inverted index
Full text search (match) are analysed in query execution


https://www.elastic.co/guide/en/elasticsearch/reference/current/common-options.html#date-math

https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-regexp-query.html#regexp-syntax


screen ~/Library/Containers/com.docker.docker/Data/vms/0/tty


financial-api-prod.v3.10


curl -X GET   'http://prod-fncl-api.wirecard.int/financial-api/v2/statements?begin=2019-11-23&end=2019-11-23'   -H 'Postman-Token: d93b1b45-6e96-43dc-89d0-f340edcb120d'   -H 'cache-control: no-cache'   -H 'mpa: MPA-ZWJSR8HXOR9K'




