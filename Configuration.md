In order to run a Kafka instance, one needs to configure the broker first, and maybe even the ZooKeeper instance as well. 

## Kafka

Configuration is done by editing the `server.properties` file from `KAFKA_HOME/config/` folder. The most important settings to take care of are:
- **broker.id** - The id of the broker. This must be set to a unique integer for each broker.
- **listeners** - The address the socket server listens on. It will get the value returned from java.net.InetAddress.getCanonicalHostName() if not configured.
- **log.dirs** - A comma seperated list of directories under which to store log files
- **zookeeper.connect** - Zookeeper connection string. This is a comma separated host:port pairs, each corresponding to a zookeeper server. 

Some optional settings that can prove useful:
- **delete.topic.enable** - Switch to enable topic deletion or not, default value is false.
- **num.partitions** - The default number of log partitions per topic. More partitions allow greater parallelism for consumption, but this will also result in more files across the brokers. Default value is 1.
- **log.retention.hours** - The minimum age of a log file to be eligible for deletion due to age. Default value is 168 hours (one week).

Other advanced scenarios, like a custom log flush policy, or a different number of threads handling I/O may require even more configuration. If this is the case, check the whole list of [settings](https://github.com/apache/kafka/blob/trunk/config/server.properties).

## Zookeeper

Configuration is done by editing the `zookeeper.properties` file from `KAFKA_HOME/config/` folder. The most important settings to take care of are:
- **dataDir** - The directory where the snapshot is stored.
- **clientPort** - The port at which the client will connect. Default value is 2181

Optionally, one can configure the following as well:
- **maxClientCnxns** - Limits the number of concurrent connections (at the socket level) that a single client, identified by IP address, may make to a single member of the ZooKeeper ensemble. This is used to prevent certain classes of DoS attacks, including file descriptor exhaustion. Setting this to 0 or omitting it entirely removes the limit on concurrent connections. Default value is 0.

## Setup

The current samples assume the existance of a 3 Kafka brokers cluster (each with a dedicated server.properties file), with the following configuration:
- first broker, with id #101 listening to 19101: 
    - broker.id=101
    - listeners=PLAINTEXT://:19101
    - log.dirs=/tmp/kafka-19101-logs
- second broker, with id #102 listening to 19102: 
    - broker.id=102
    - listeners=PLAINTEXT://:19102
    - log.dirs=/tmp/kafka-19102-logs
- third broker, with id #103 listening to 19103: 
    - broker.id=103
    - listeners=PLAINTEXT://:19103
    - log.dirs=/tmp/kafka-19103-logs

All 3 brokers had the following custom settings:
- delete.topic.enable=true
- zookeeper.connect=localhost:2181

Apart of these, everything else (ZooKeeper included) was represented by default values. 

This repository contains all these details in the config/*.properties files, so it may be simple to move them directly.
```shell
cp config/*.properties $KAFKA_HOME/config/
```

## Log Directories

If the above configurations are used, then the following log folders will be created:
- /tmp/kafka-19101-logs
- /tmp/kafka-19102-logs
- /tmp/kafka-19103-logs
- /tmp/zookeeper/