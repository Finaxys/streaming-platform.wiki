<!-- MarkdownTOC -->

- [Requirements](#requirements)
- [How to install](#how-to-install)
- [How to run Kibana](#how-to-run-kibana)
- [Kibana web interface](#kibana-web-interface)

<!-- /MarkdownTOC -->


<a name="requirements"></a>
## Requirements

* Linux/Unix
* At least Java 7
* A running ElasticSearch instance 

<a name="how-to-install"></a>
## How to install 

[Download](https://www.elastic.co/downloads/kibana) a Kibana version compatible with your ElasticSearch version and extract it where you want to install it.

Further on, the environment variable $KIBANA_HOME will contain the path to the Kibana installation folder.

<a name="how-to-run-kibana"></a>
## How to run Kibana

> ```ruby
> $KIBANA_HOME/bin/kibana &
> ```

<a name="kibana-web-interface"></a>
## Kibana web interface

> [http://localhost:5601/app/kibana](http://localhost:5601/app/kibana) to get acces to Kibana interface
> [http://localhost:5601/status](http://localhost:5601/status) to get the Kibana server status
