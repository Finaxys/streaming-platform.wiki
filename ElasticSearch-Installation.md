<!-- MarkdownTOC -->

- [Requirements](#requirements)
- [How to install](#how-to-install)
- [How to run ElasticSearch](#how-to-run-elasticsearch)
- [ElasticSearch-head plugin](#elasticsearch-head-plugin)

<!-- /MarkdownTOC -->




<a name="requirements"></a>
## Requirements

* Linux/Unix
* At least Java 7

<a name="how-to-install"></a>
## How to install 

Just [download](https://www.elastic.co/downloads/elasticsearch) and extract ElasticSearch where you want to install it. Here, we are using the last version available (2.3.5).

Further on, the environment variable `$ELASTIC_HOME` will contain the path to the ElasticSearch installation folder.

<a name="how-to-run-elasticsearch"></a>
## How to run ElasticSearch 

Run a local ElasticSearch instance in daemon:
> ```ruby
> $ELASTIC_HOME/bin/elasticsearch -d
> ```

Check your local ElasticSearch instance through: 

> [http://localhost:9200/](http://localhost:9200/).

Your favorite browser should return a JSON message:

>

```json
{
  "name" : "my-node",
  "cluster_name" : "my-cluster",
  "version" : {
    "number" : "2.3.5",
    "build_hash" : "90f439ff60a3c0f497f91663701e64ccd01edbb4",
    "build_timestamp" : "2016-07-27T10:36:52Z",
    "build_snapshot" : false,
    "lucene_version" : "5.5.0"
  },
  "tagline" : "You Know, for Search"
}
```
>

Your local ElasticSearch instance was launched with a default configuration.
However, you can change the configuration of your ElasticSearch instance through the file:
> ```ruby
> $ELASTIC_HOME/config/elasticsearch.yml
> ```

<a name="elasticsearch-head-plugin"></a>
## ElasticSearch-head plugin

ElasticSearch-Head is a web front end for browsing and interacting with an ElasticSearch cluster.

To install it, just copy/paste en run the following command: 
> ```ruby
> $ELASTIC_HOME/bin/plugin install mobz/elasticsearch-head
> ```

Check the ElasticSearch-Head plugin through: 

> [http://localhost:9200/_plugin/head/](http://localhost:9200/_plugin/head/)
