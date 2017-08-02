In order to run a Kafka instance, one needs to configure the broker first. 

Configuration is done by editing the `server.properties` file from `KAFKA_HOME/config/` folder. The most important settings to take care of are:
- **broker.id** - The id of the broker. This must be set to a unique integer for each broker.
- **listeners** - The address the socket server listens on. It will get the value returned from java.net.InetAddress.getCanonicalHostName() if not configured.
- **log.dirs** - A comma seperated list of directories under which to store log files
- **zookeeper.connect** - Zookeeper connection string. This is a comma separated host:port pairs, each corresponding to a zookeeper server. 

Some optional settings that can prove useful:
- delete.topic.enable - Switch to enable topic deletion or not, default value is false
- num.partitions - The default number of log partitions per topic. More partitions allow greater parallelism for consumption, but this will also result in more files across the brokers.
- log.retention.hours - The minimum age of a log file to be eligible for deletion due to age. Default value is one week.

Other advanced scenarios, like a custom log flush policy, or a different number of threads handling I/O may require even more configuration. If this is the case, check the whole list of [settings](https://github.com/apache/kafka/blob/trunk/config/server.properties).