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
#### syslog
#### avro
#### netcat
#### exec
#### spooldir
#### http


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

Save this in a file. For example: example.config

## Start agent

    $ flume-ng agent \
        --conf /etc/flume-ng/conf \
        --conf-file ./example.conf \
        --name myAgent \
        -Dflume.root.logger=INFO,console