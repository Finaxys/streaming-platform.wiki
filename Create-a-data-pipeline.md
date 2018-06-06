<!-- MarkdownTOC -->
- [What is a data pipeline ?](#what-is-a-data-pipeline)

<!-- /MarkdownTOC -->

<a name="what-is-a-data-pipeline"></a>
## What is a data pipeline ?
It is a data processing engine that runs inside your applications, APIs and jobs, to filter, transform and migrate data.
It refers to any set of processing elements that move data from one system to another, possibliy transforming the data along the way.

Below, you can see an example of data pipeline :

![data-pipeline](https://github.com/Finaxys/streaming-platform/blob/master/images/data-pipeline.png)

### Data source
It is the location where the data that is being used come from (ATOM, Twitter, IoT...).

[ATOM](https://github.com/Finaxys/streaming-platform/wiki/What-is-ATOM) is a general environment for agent-based simulations of stock markets.
In our project streaming-platform, we use ATOM as a data source to generate a large amount of data in real time, and these data are going to be consumed by [stream-layer2](https://github.com/Finaxys/streaming-platform/tree/master/stream-layer2) in a single topic (an entity where we can send a message to and read a message from in our application).

ATOM generates these kind of data : 

  > Order;DD;Léa;751;L;A;13;49;-1;1526461059216
  
  > Agent;Alain;8272;HD;-88;12;1526461058604
  
  > Price;HD;12;11;B;Alain-748;Laurie-778;12;16;1526461057992
  
  > Exec;Laurie;777;1526461057584

For more information, click [here](https://github.com/Finaxys/streaming-platform/wiki/ATOM-Simulation-Anatomy).

### What is Kafka ?
[Apache Kafka](https://kafka.apache.org/) is a distributed messaging queue providing real-times analytics. It is a fast, scalable, durable, and fault-tolerant, publish-subscribe message system.
You can take a look at the official [Quickstart](https://kafka.apache.org/quickstart).
   
In our project, we use Kafka to collect data from the data source in real time.
   
### What is Flink ?
Apache Flink is an open-source stream processing framework for distributed, high-performing, always available, and accurate data streaming applications.

In our case, we both extract data from Kafka topic and then we analyze and transform it in real time with in order to obtain relevant analyzes in real time on a large amount of data. Below, is a description of our project : 

AgentConsumer collects data from "TopicSAAS" topic using AgentSchema(). This one allows to serialize and deserialize data. Then it aggregates