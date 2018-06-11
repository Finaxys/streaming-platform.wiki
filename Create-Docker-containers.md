<!-- MarkdownTOC -->
- [Docker architecture](#docker-architecture)
- [Glossary](#glossary)
- [Create docker containers](#create-docker-containers)

<!-- /MarkdownTOC -->

After you've installed Docker, you can run 3 containers: Zookeeper container, Kafka container and Flink Container.

<a name="docker-architecture"></a>
## Docker architecture

![docker-architecture](https://github.com/Finaxys/streaming-platform/blob/master/images/docker-architecture.png)

On the image below,

Infrastructure : Correspond to the hardware (CPU, SSD...)<br/>
Host OS : Correspond to the distribution (Ubuntu, CentOS...)<br/>
Docker : A container having containers inside (Kafka, Zookeeper, Flink)<br/>

**Why choosing Docker instead of Virtual Machine ?<br />**

On the one hand, a **Virtual Machine** is a virtual server that emulates a hardware server. A VM relies on the sytem's physical hardware to emulate the exact same environment on which you install your application.<br/>
On the other hand, a **container** is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it.<br />
For more information, check out our [Docker documentation](https://github.com/Finaxys/streaming-platform/wiki/Docker-Installation).

<a name="glossary"></a>
## Glossary
### Volume
In order to be able to save (persist) data and also to share data between containers, Docker came up with the concept of volumes.<br/>
Quite simply, volumes are directories (or files) that are outside of the default Union File System and exist as normal directories and files on the host filesystem.

<a name="create-docker-container"></a>
## Create docker containers

Requirement : <br/>

Make sure you have Docker and docker-compose installed. If not, you can follow the [Docker Install documentation](https://github.com/Finaxys/streaming-platform/wiki/Docker-Installation).

In stream-layer2, create a file named `Dockerfile`

    # Download the image of Maven from DockerHub
    FROM maven:3.5.2-jdk-8
    # Create a volume
    VOLUME /home/finaxys/StreamingAsAService/streaming-platform/stream-layer2
    VOLUME /home/finaxys/.m2
    RUN mkdir /docker/proj /docker/flink -p
    RUN cd /docker/flink && wget https://archive.apache.org/dist/flink/flink-1.4.2/flink-1.4.2-bin-scala_2.11.tgz
    COPY pom.xml /docker/proj/pom.xml
    COPY src /docker/proj/src
    # Open Flink container's port 8081
    EXPOSE 8081
    # Build
    RUN cd /docker/proj && mvn clean && mvn package
    # Unzip
    RUN cd /docker/flink && tar -xf flink-1.4.2-bin-scala_2.11.tgz

In the root path of streaming-platform, create a file named `docker-compose.yml`. Add the following code :                                                                                                                                                                      
                                                                                                                                                                                                                                                                                                                                                               
    version: '2'
    services:
        kafka:
          image: "wurstmeister/kafka"
          ports:
            - "9092:9092"
          hostname: kafka
          links:
            - zookeeper
          environment:
            - KAFKA_ADVERTISED_HOST_NAME=kafka
            - KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181
            - KAFKA_ADVERTISED_PORT=9092

        zookeeper:
          image: wurstmeister/zookeeper
          ports:
            - "2181:2181"
          hostname: zookeeper

        flink:
          build: <./your-project-directory>
          volumes:
            - /opt/volumes/m2/:/usr/share/maven/ref/repository
            - /opt/volumes/m2r/:/root/.m2
          links:
            - kafka
          ports:
            - "8081:8081"
          command: /bin/bash -c "cd /docker/flink/flink-1.4.2 && ./bin/start-local.sh && ./bin/flink run /docker/proj/target/<your-project.jar>"

Replace the data between <> with your own data.<br /> Moreover, `<your-project.jar>` can be found by looking at your project `pom.xml`.

    <artifactId>FinanceFlinkProject</artifactId>
    <version>0.1</version>
    <packaging>jar</packaging>

This will output FinanceFlinkProject-0.1.jar

### Build and run the containers
    cd streaming-platform 
    sudo docker-compose build --> Build docker-compose.yml
    sudo docker-compose up --> Run the 3 containers (Kafka, Zookeeper and Flink)

### In order to set the static IPs, add in the bottom of docker-compose.yml :
    networks:
      vpcbr:
          driver: bridge
            ipam:
              config:
               - subnet: 10.5.0.0/16
                 gateway: 10.5.0.1

### Add both Kafka's and Zookeeper's container IP address to the /etc/hosts file like this : 
    10.5.0.5      kafka
    10.5.0.6      zookeeper

### Modify in your project the broker list to < IPAddress >:9092.
Example :

    bootstrap.kafka.servers=172.18.0.3:9092
