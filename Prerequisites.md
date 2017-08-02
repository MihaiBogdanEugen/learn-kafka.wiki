In order to run Apache Kafka, one must install the following first:
- [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Scala](https://www.scala-lang.org/download/) 

Furthermore, in order to build the code samples, one needs the following:
- [Maven](https://maven.apache.org/download.cgi)

Last but not least, install [Apache Kafka](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.11.0.0/kafka_2.12-0.11.0.0.tgz):
```shell
curl -O http://artfiles.org/apache.org/kafka/0.11.0.0/kafka_2.12-0.11.0.0.tgz
mkdir -p $HOME/Applications/
tar -xzvf kafka_2.12-0.11.0.0.tgz -C $HOME/Applications/
KAFKA_HOME=$HOME'/Applications/kafka_2.12-0.11.0.0/'
```


All code samples were tested using:
- Oracle JDK 8u144
- Scala 2.12.3
- Apache Maven 3.5.0
- Apache Kafka 0.11.0.0

