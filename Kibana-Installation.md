# Kibana

## Requirements

* Linux/Unix
* At least Java 7
* A running ElasticSearch instance 

## How to install 

[Download](https://www.elastic.co/downloads/kibana) a Kibana version compatible with your ElasticSearch version and extract it where you want to install it.

Further on, the environment variable $KIBANA_HOME will contain the path to the Kibana installation folder.

## How to run a Kibana

> ```ruby
> $KIBANA_HOME/bin/kibana &
> ```

Check the Kibana interface through: 

> [http://localhost:5601/app/kibana](http://localhost:5601/app/kibana) to get acces to Kibana interface
> [http://localhost:5601/status](http://localhost:5601/status) to get the Kibana server status
