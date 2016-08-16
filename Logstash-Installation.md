# Logstash

## Requirements

* Linux
* At least Java 7

## How to install 

Just [download](https://www.elastic.co/downloads/logstash) and extract Logstash where you want to install it. Here, we are using the last version available (2.3.4).

Further on, the environment variable `$LOGSTASH_HOME` will contain the path to the Logstash installation folder.

## How to configure Logstash to consume data from Kafka topic and send it to Elasticsearch 

Create a Logstash configuration file named test.config:
> ```ruby
> input {
> 	kafka {
> 		topic_id => "atomTopic"
> 		type => "atom"
> 		codec => "plain"
> 	}
> }
> 
> filter {
> 	if [message] =~ /^Agent/ {
> 		csv {
> 			separator => ";"
> 			columns => ["Trace", "AgentName", "Cash", "ObName", "Executed", "Price", "Ts"]
> 		}
> 
> 		date {
> 			match => ["Ts", "YYYY-MM-dd;HH:mm:ss.SSS", "UNIX_MS"]
> 			target => "@timestamp"
> 		}
> 	} elseif [message] =~ /^Order/ {
> 		csv {
> 			separator => ";"
> 			columns => ["Trace", "ObName", "Sender", "ExtId", "Type", "Id", "Quantity", "Direction", "Price", "Validity", "Ts"]
> 		}
> 
> 		date {
> 			match => ["Ts", "YYYY-MM-dd;HH:mm:ss.SSS", "UNIX_MS"]
> 			target => "@timestamp"
> 		}
> 	}
> 	else {
> 		drop {}
> 	}
> }
> 
> output {
> 	stdout { 
> 		codec => rubydebug 
> 	}
>
> 	elasticsearch { 
> 	}
> }
> ```

## How to run a Logstash agent 

Run a Logstash agent with the configuration file test.config:
> ```ruby
> $LOGSTASH_HOME/bin/logstash agent -f ../config/test.config
> ```
