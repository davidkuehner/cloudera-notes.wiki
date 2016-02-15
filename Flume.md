# Goals:
1. Ingest real-time and near-real time streaming data into HDFS using Flume

# Documentation:
http://archive-primary.cloudera.com/cdh5/cdh/5/flume-ng-1.5.0-cdh5.3.2/

# General

3 components need to be defined:

1. source
2. sink
3. channel

## Source

### Types
#### avro
Listens on Avro port and receives events from external Avro client streams.
Additional properties:

    myAgent.sources.mySource.type = avro
    myAgent.sources.mySource.bind = 0.0.0.0
    myAgent.sources.mySource.port = 4141

#### thrift
Listens on Thrift port and receives events from external Thrift client streams.
Additional properties:

    myAgent.sources.mySource.type = thrift
    myAgent.sources.mySource.bind = 0.0.0.0
    myAgent.sources.mySource.port = 4141

#### exec
Exec source runs a given Unix command
Additional properties:

    myAgent.sources.mySource.type = exec
    myAgent.sources.mySource.command = tail -F /var/log/secure

#### spooldir
This source lets you ingest data by placing files to be ingested into a “spooling” directory on disk.
Additional properties:

    myAgent.sources.mySource.type = spooldir
    myAgent.sources.mySource.spoolDir = /var/log/apache/flumeSpool

#### syslog
Reads syslog data and generate Flume events.
Additional properties:

    myAgent.sources.mySource.type = syslogtcp #or syslogudp
    myAgent.sources.mySource.port = 5140
    myAgent.sources.mySource.host = localhost

#### http
A source which accepts Flume Events by HTTP POST and GET.
Additional properties:

    myAgent.sources.mySource.type = http
    myAgent.sources.mySource.port = 5140

#### netcat
A netcat-like source that listens on a given port and turns each line of text into an event. Acts like nc -k -l [host] [port].

Additional properties:
    myAgent.sources.mySource.type = netcat
    myAgent.sources.mySource.bind = 0.0.0.0
    myAgent.sources.mySource.port = 6666

# 1. Ingest real-time and near-real time streaming data

## Configuration

    myAgent.sources = mySource
    myAgent.sinks = mySink
    myAgent.channels = myChannel
    
    myAgent.channels.myChannel.type = memory
    
    myAgent.sources.mySource.type = spooldir
    myAgent.sources.mySource.spoolDir = /var/data/incoming
    myAgent.sources.mySource.channels = myChannel
    
    myAgent.sinks.mySink.type = hdfs
    myAgent.sinks.mySink.path = /data/logs
    myAgent.sinks.mySink.channels = myChannel

Save this in a file. For example: myAgent.conf

## Start the agent

    $ flume-ng agent \
        --conf /etc/flume-ng/conf \
        --conf-file ./myAgent.conf \
        --name myAgent \
        -Dflume.root.logger=INFO,console