# Kafka multi-broker cluster Installation

## Download kafka
    cd /root/kafka
    wget http://apache.crihan.fr/dist/kafka/0.8.2.2/kafka_2.10-0.8.2.2.tgz

## Extract it
    tar -xvf kafka_2.10-0.8.2.2.tgz
    cd kafka_2.10-0.8.2.2

## Edit server configuration 
    cp config/server.properties config/server-n.properties (n = server-id 0->2)
    vm config/server-n.properties
        - change params :
                config/server-n.properties:
                    broker.id=n
                    port=9092+(n)
                    log.dir=/tmp/kafka-logs-n

## Start zookeeper 
    if it was started via Ambari, don't do it.
    bin/zookeeper-server-start.sh config/zookeeper.properties > logs/zookeeper.log &

## Start kafka
    bin/kafka-server-start.sh config/server-n.properties > logs/kafka.log &

## Create partitioned and replicated topic
    bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor n --partitions n --topic my-partitioned-topic

## Describe the new topic
    bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-partitioned-topic

## Send a message from server with n-id
    bin/kafka-console-producer.sh --broker-list localhost:9092+(n) --topic my-partitioned-topic

## Start a consumer
    bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic my-partitioned-topic --from-beginning