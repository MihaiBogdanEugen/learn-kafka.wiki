In order to start or stop Apache Kafka instances, one can use the provided scripts. And since every Kafka distribution contains a ZooKeeper copy as well, there are similar scripts to use for ZooKeeper nodes.

## ZooKeeper

### Start ZooKeeper
```shell
$KAFKA_HOME/bin/zookeeper-server-start.sh $KAFKA_HOME/config/zookeeper.properties
```

### Stop ZooKeeper
```shell
$KAFKA_HOME/bin/zookeeper-server-stop.sh
```

## Kafka

### Start Kafka node #101
```shell
$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server-101.properties
```

### Start Kafka node #102
```shell
$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server-102.properties
```

### Start Kafka node #103
```shell
$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server-103.properties
```

### Stop Kafka
```shell
$KAFKA_HOME/bin/kafka-server-stop.sh
```

## Reset
In order to reset the current state of any of the components (Zookeeper and Kafka nodes), one must delete the log folders created:
```shell
rm -rf /tmp/kafka-*-logs/
rm -rf /tmp/zookeeper/
```