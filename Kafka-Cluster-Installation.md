# Kafka multi-broker cluster Installation

<!-- MarkdownTOC -->

- [Download kafka](#download-kafka)
- [Extract it](#extract-it)
- [Edit server configuration](#edit-server-configuration)
- [Start zookeeper](#start-zookeeper)
- [Start kafka](#start-kafka)
- [Create partitioned and replicated topic](#create-partitioned-and-replicated-topic)
- [Describe the new topic](#describe-the-new-topic)
- [Send a message from server with n-id](#send-a-message-from-server-with-n-id)
- [Start a consumer](#start-a-consumer)

<!-- /MarkdownTOC -->


<a name="download-kafka"></a>
## Download kafka
    cd /root/kafka
    wget http://apache.crihan.fr/dist/kafka/0.8.2.2/kafka_2.10-0.8.2.2.tgz

<a name="extract-it"></a>
## Extract it
    tar -xvf kafka_2.10-0.8.2.2.tgz
    cd kafka_2.10-0.8.2.2

<a name="edit-server-configuration"></a>
## Edit server configuration 
    cp config/server.properties config/server-n.properties (n = server-id 0->2)
    vm config/server-n.properties
        - change params :
                config/server-n.properties:
                    broker.id=n
                    port=9092+(n)
                    log.dir=/tmp/kafka-logs-n

<a name="start-zookeeper"></a>
## Start zookeeper 
    if it was started via Ambari, don't do it.
    bin/zookeeper-server-start.sh config/zookeeper.properties > logs/zookeeper.log &

<a name="start-kafka"></a>
## Start kafka
    bin/kafka-server-start.sh config/server-n.properties > logs/kafka.log &

<a name="create-partitioned-and-replicated-topic"></a>
## Create partitioned and replicated topic
    bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor n --partitions n --topic my-partitioned-topic

<a name="describe-the-new-topic"></a>
## Describe the new topic
    bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-partitioned-topic

<a name="send-a-message-from-server-with-n-id"></a>
## Send a message from server with n-id
    bin/kafka-console-producer.sh --broker-list localhost:9092+(n) --topic my-partitioned-topic

<a name="start-a-consumer"></a>
## Start a consumer
    bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic my-partitioned-topic --from-beginning