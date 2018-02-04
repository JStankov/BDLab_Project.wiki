# NYC cab price prediction
## Documentation
We realised our project on the cloudera quickstart vm 5.12.0.
First things to do:
- Start the cloudera manager
- Download, distribute and activate:
 -- CDH 5.12
 -- 0.11.0 Kafka 3.0.0
- On your VM install Anaconda 2 for Linux 64Bit and use conda to install jupyter - set the Pyspark paths to the right directory
### Kafka
The following configurations and lines worked for me:

The cloudera manager has to be started and Kafka and Zookeeper Service need to be on. In this case no server-start and -stop commands for zookeeper and kafka are needed. The rest of the configuration happens in the terminal.

The environment variable has to be set to the JDK installation directory before using the command-line tools:
export JAVA_HOME=/usr/java/jdk1.7.0_67-cloudera

The Kafka command line tools are accessed if you change the directory to: 
/opt/cloudera/parcels/KAFKA/lib/kafka/bin/

A test topic is created by:
kafka-topics --create --zookeeper cloudera.quickstart:2181 --replication-factor 1 --partitions 1 --topic test
(replication factor: how many servers; number of partitions: how many consumers)

You can check your created topics with: 
kafka-topics --list --zookeeper cloudera.quickstart:2181
A list with the topics you created is displayed

Implementing the broker:
kafka-console-producer --broker-list cloudera.quickstart:9092 --topic test
(check the port of your host in the cloudera manager and subsribe to the right topic)

In order to attach a csv file to the topic use the following code instead of the first one + change the path to where your file is located:
kafka-console-producer --broker-list quickstart.cloudera:9092 --topic test < /home/cloudera/Downloads/TEST2.csv

implementing the consumer:
-Open a new terminal and change to the kafka/bin directory as described above
-command: kafka-console-consumer --zookeeper quickstart.cloudera:2181 --topic test --from-beginning


### Spark

### Static modelling
- Python xxx
- Libraries: pandas, sklearn, numpy, matplotlib.pyplot