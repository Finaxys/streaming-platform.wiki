# Kafka Installation

## Download kafka
    cd /root/kafka
    wget http://apache.crihan.fr/dist/kafka/0.8.2.2/kafka_2.10-0.8.2.2.tgz

## Extract it
    tar -xvf kafka_2.10-0.8.2.2.tgz
    cd kafka_2.10-0.8.2.2

## Start zookeeper 
    bin/zookeeper-server-start.sh config/zookeeper.properties > zookeeper.log &

## Edit server configuration 
    cp config/server.properties config/server-n.properties (n = server-id 0->2)
    vm config/server-n.properties
        - change params :
                config/server-n.properties:
                    broker.id=n
                    port=9092+(n)
                    log.dir=/tmp/kafka-logs-n