# NYC cab price prediction
## Documentation
We realised our project on the cloudera quickstart vm 5.12.0.
First things to do:
- Start the cloudera manager
- Download, distribute and activate:
 - CDH 5
 - Kafka 3.0.0
- On your VM install Anaconda 3-5.0.1 for Linux 64Bit and use conda to install jupyter
### Kafka
The environment variable has to be set to the JDK installation directory before using the command-line tools.
export JAVA_HOME=/usr/java/jdk1.7.0_67-cloudera

When you have activated Kafka in the cloudera manager you can access the Kafka command line tools if you change the directory to: /opt/cloudera/parcels/KAFKA/lib/kafka/bin/

The Zookeeper server should be started.

A test topic is created by:
kafka-topics --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test1
(replication factor: how many servers; number of partitions: how many consumers)

You can check your created topics with: 
kafka-topics --list --zookeeper localhost:2181

implementing the broker:
kafka-console-producer --broker-list localhost:31 --topic test1
(check the port of your host in the cloudera manager and subsribe to the right topic)


### Spark
### Static modelling
- Python xxx
- Libraries: pandas, sklearn, numpy, matplotlib.pyplot