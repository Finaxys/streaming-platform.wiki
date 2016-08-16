<!-- MarkdownTOC -->

- [How to install](#how-to-install)
- [How to run HBase](#how-to-run-hbase)

<!-- /MarkdownTOC -->


<a name="how-to-install"></a>
## How to install 

Download the HBase 1.1.2 tar:
> ```ruby
> wget http://apache.crihan.fr/dist/hbase/1.1.2/hbase-1.1.2-bin.tar.gz
> ```

Extract it:
> ```ruby
> tar xvf hbase-1.1.2-bin.tar.gz
> ```

edit conf/hbase-site.xml :
> ```ruby
> <?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///tmp/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/tmp/zookeeper</value>
  </property>
  <property> 
    <name>hbase.zookeeper.property.clientPort</name> 
    <value>2182</value>
  </property>
</configuration>
> ```

<a name="how-to-run-hbase"></a>
## How to run HBase 

Run a local HBase instance:
> ```ruby
> bin/start-hbase.sh >hbase.log & 
> ```

Check your local HBase instance through: 

> [http://localhost:16010/](http://localhost:16010/).
