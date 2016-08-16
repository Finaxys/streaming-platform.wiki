# Elasticsearch

*TODO*

## Requirements

* Linux/Unix
* At least Java 7
* The command line wget

## How to install 

Just [download](https://www.elastic.co/downloads/elasticsearch) and extract ElasticSearch where you want to install it. Here, we are using the last version available (2.3.5).

Further on, the environment variable `$ELASTIC_HOME` will contain the path to the ElasticSearch installation folder.

## How to run ElasticSearch 

Run a local ElasticSearch instance in daemon:
> ```ruby
> $ELASTIC_HOME/bin/elasticsearch -d
> ```

Check your local ElasticSearch instance through: 

> [http://localhost:9200/](http://localhost:9200/).

Your favorite browser should return a JSON message:

```json
{
  "name" : "my-node", // your node name
  "cluster_name" : "my-cluster", // your cluster name
  "version" : {
    "number" : "2.3.5", // the version of ElasticSearch you are using
    "build_hash" : "90f439ff60a3c0f497f91663701e64ccd01edbb4",
    "build_timestamp" : "2016-07-27T10:36:52Z",
    "build_snapshot" : false,
    "lucene_version" : "5.5.0"
  },
  "tagline" : "You Know, for Search"
}
```

Your local ElasticSearch instance was launched with a default configuration.
However, you can change the configuration of your ElasticSearch instance through the file:
> ```ruby
> $ELASTIC_HOME/config/elasticsearch.yml
> ```

## ElasticSearch-head plugin

ElasticSearch-Head is a web front end for browsing and interacting with an ElasticSearch cluster.

To install it, just copy/paste en run the following command: 
> ```ruby
> $ELASTIC_HOME/bin/plugin install mobz/elasticsearch-head
> ```

Check the ElasticSearch-Head plugin through: 

> [http://localhost:9200/_plugin/head/](http://localhost:9200/_plugin/head/)
