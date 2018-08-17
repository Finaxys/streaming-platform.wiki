Streaming-platform is a project that takes a large volume of data from ATOM, and then uses Kafka and Flink to process this data in real time. 

<!-- MarkdownTOC -->
- [Environment installation](#environment-installation)
- [Data pipeline](#what-is-a-data-pipeline)
- [Data source](#what-is-a-data-source)
- [Kafka](#what-is-kafka)
- [Flink](#what-is-flink)

- [ELK](#what-is-elk)

- [Run the entire data pipeline](#run-the-entire-data-pipeline)

<!-- /MarkdownTOC -->


<a name="environment-installation"></a>
## Environment installation
To run the environment, there are some prerequisites : 
 - [Install Flink](https://ci.apache.org/projects/flink/flink-docs-release-1.5/quickstart/setup_quickstart.html)
 - [Install Kafka](https://github.com/Finaxys/streaming-platform/wiki/Kafka-Cluster-Installation)

<a name="what-is-a-data-pipeline"></a>
## Data pipeline
It is a data processing engine that runs inside your applications, APIs and jobs, to filter, transform and migrate data.<br/>
It refers to any set of processing elements that move data from one system to another, possibly transforming the data along the way.

Below, you can see an example of data pipeline :

![data-pipeline](https://github.com/Finaxys/streaming-platform/blob/master/images/data-pipeline.png)

<a name="what-is-a-data-source"></a>
### Data source
It is the location where the data that is being used come from (ATOM, Twitter, IoT...).

[ATOM](https://github.com/Finaxys/streaming-platform/wiki/What-is-ATOM) is a general environment for agent-based simulations of stock markets.<br />
In our project streaming-platform, we use ATOM as a data source to generate a large amount of data in real time, and these data are going to be consumed by [stream-layer2](https://github.com/Finaxys/streaming-platform/tree/master/stream-layer2) in a single topic (an entity where we can send a message to and read a message from in our application).

ATOM generates these kind of data : 

  > Order;DD;Léa;751;L;A;13;49;-1;1526461059216
  
  > Agent;Alain;8272;HD;-88;12;1526461058604
  
  > Price;HD;12;11;B;Alain-748;Laurie-778;12;16;1526461057992
  
  > Exec;Laurie;777;1526461057584

For more information, click [here](https://github.com/Finaxys/streaming-platform/wiki/ATOM-Simulation-Anatomy).

<a name="what-is-kafka"></a>
## Kafka
[Apache Kafka](https://kafka.apache.org/) is a distributed messaging queue providing real-times analytics. It is a **fast**, **scalable**, **durable**, and **fault-tolerant**, **publish-subscribe message** system. You can take a look at the official [Quickstart documentation](https://kafka.apache.org/quickstart).<br/>
In this streaming-platform project, we use Kafka to collect data from the data source in real time.

<a name="what-is-flink"></a>
## Flink
Apache Flink is an open-source stream processing framework for **distributed**, **high-performing**, **always available**, and **accurate data streaming** applications.


In our case, we both extract data from Kafka topic and then we analyze and transform it in real time with in order to obtain relevant analyzes in real time on a large amount of data. Below, is a description of our usage of Flink :

#### ./src/main/java/com.finaxys/flink
* **AgentConsumer** collects data from `TopicSAAS` topic using `AgentSchema`.<br/>
   AgentSchema allows to serialize and deserialize data.<br/>
   Then it aggregates the sum of the value of the attribute `Cash` grouped by `Agent` in real time, using Table API & SQL.<br/>
   Finally, it reinjects the result `(Agent;Sum_of_cash)` in another Kafka topic named `ResultCashByAgents`.

* **PriceConsumer** collects data from `TopicSAAS` topic using `CashByAgentSchema` for serialization/deserialization.<br/>
  Then it keeps the minimum of `bestAskPrice` (best current buy price) and the `bestBidPrice` (best current sell price) grouped by `obName` (the price name).<br/>
  Finally, it reinjects the result `(Price;bestAskPrice;bestBidPrice)` in another Kafka topic named `ResultMinMaxPrice`.

<a name="what-is-elk"></a>
## ELK
"ELK" is the acronym for three open source projects: Elasticsearch, Logstash, and Kibana.

Elasticsearch is a search and analytics engine. Logstash is a server‑side data processing pipeline that ingests data from multiple sources simultaneously, transforms it, and then sends it to a "stash" like Elasticsearch. Kibana lets users visualize data with charts and graphs in Elasticsearch.
  
The Elastic Stack is the next evolution of the ELK Stack.

<a name="run-the-entire-data-pipeline"></a>
## Run the entire data pipeline
Start zookeeper<br/>
`bin/zookeeper-server-start.sh config/zookeeper.properties`

Start kafka<br/>
`bin/kafka-server-start.sh config/server.properties`

Create a basic topic named: TopicSAAS<br />
`bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic TopicSAAS`

List all the topics<br />
`bin/kafka-topics.sh --list --zookeeper localhost:2181`

Describe TopicSAAS<br />
`bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic TopicSAAS`

Start a producer<br />
`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic TopicSAAS`

Start a consumer<br />
`bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic TopicSAAS --from-beginning`

Start Elastic Search (http://localhost:9200)<br />
`./bin/elasticsearch`

Start Logstash<br />
`./bin/logstash`

Start Kibana (http://localhost:5601)<br />
`./bin/kibana`

Generate data with Atom<br />
`In streaming-platform project -> ./inject-layer/ -> Start AtomGenerate`

Launch AgentConsumer (and repeat the same process for _OrderConsumer_ and _PriceConsumer_)<br />
`In streaming-platform project -> ./stream-layer2/ -> Start AgentConsumer`






