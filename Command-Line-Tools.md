In the `$KAFKA_HOME/bin/` folder there are some useful command line tools one could use.

## Topics

### Create topic 'sensors.first' with 1 partitions and a replication factor of 3
```shell
$KAFKA_HOME/bin/kafka-topics.sh --create \
--zookeeper localhost:2181 \
--topic sensors.first \
--replication-factor 3 \
--partitions 1
```
### Create topic 'sensors.second' with 2 partitions and a replication factor of 3
```shell
$KAFKA_HOME/bin/kafka-topics.sh --create \
--zookeeper localhost:2181 \
--topic sensors.second \
--replication-factor 3 \
--partitions 2
```
### Create topic 'sensors.third' with 3 partitions and a replication factor of 3
```shell
$KAFKA_HOME/bin/kafka-topics.sh --create \
--zookeeper localhost:2181 \
--topic sensors.third \
--replication-factor 3 \
--partitions 3
```
### Delete topic 'sensors.first'
```shell
$KAFKA_HOME/bin/kafka-topics.sh --delete \
--zookeeper localhost:2181 \
--topic sensors.first
```
### List all topics
```shell
$KAFKA_HOME/bin/kafka-topics.sh --list \
--zookeeper localhost:2181
```
### Describe all topics
```shell
$KAFKA_HOME/bin/kafka-topics.sh --describe \
--zookeeper localhost:2181 
```
### Describe topic 'sensors.first'
```shell
$KAFKA_HOME/bin/kafka-topics.sh --describe \
--zookeeper localhost:2181 \
--topic 'sensors.first' \
```
### Alter topic 'sensors.first' by increasing the partitions number from 1 to 4
```shell
$KAFKA_HOME/bin/kafka-topics.sh --alter \
--zookeeper localhost:2181 \
--topic 'sensors.first' \
--partitions 4
```

## Produce Messages

### Produce a message on topic 'sensors.first'
```shell
$KAFKA_HOME/bin/kafka-console-producer.sh \
--broker-list localhost:19000 \
--topic 'sensors.first'
```
### Produce 999999 random messages, of 100 bytes each, with a throughput of 10 messages per second, on topic 'sesors.first'
```shell
$KAFKA_HOME/bin/kafka-producer-perf-test.sh \
--topic events.emails \
--num-records 999999 \
--record-size 100 \
--throughput 10 \
--producer-props bootstrap.servers=localhost:19000 key.serializer=org.apache.kafka.common.serialization.StringSerializer value.serializer=org.apache.kafka.common.serialization.StringSerializer
```

## Consume Messages

### Consume all messages from topic 'sensors.first'
```shell
$KAFKA_HOME/bin/kafka-console-consumer.sh \
--zookeeper localhost:2181 \
--topic 'sensors.first' \
--from-beginning
```