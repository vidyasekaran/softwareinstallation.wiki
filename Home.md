Welcome to the softwareinstallation wiki!

Start eclipse 
/home/guru/eclipse/java-oxygen/eclipse> ./eclipse

Install Scale IDE for eclipse
https://community.hortonworks.com/questions/55289/how-to-install-scala-eclipse-ide-in-linux.html

Install kafka 
wget http://www-us.apache.org/dist/kafka/1.0.0/kafka_2.11-1.0.0.tgz

Start kafka
guru@davebeast:~/hadoop_training/kafka_2.11-1.0.0/bin$ ./kafka-server-start.sh ../config/server.properties

Refered to send /receive message thru consumer/producer
https://devops.profitbricks.com/tutorials/install-and-configure-apache-kafka-on-ubuntu-1604-1/

Check Nifi logs
/home/guru/nifi-1.4.0/logs/nifi-app.log

Install Apache NIFI
wget http://www-us.apache.org/dist/nifi/1.4.0/nifi-1.4.0-bin.tar.gz

Site referred to configure Apache NIFI
http://www.geoinsyssoft.com/apache-nifi-installation-ubuntu/

To run NiFi in the foreground, run 
bin/nifi.sh run

To run NiFi in the background, instead run 
bin/nifi.sh start

To install the application as a service, navigate to the installation directory in a 
Terminal window and execute the command 
bin/nifi.sh install 

For example, to install NiFi as a service with the name dataflow, use the command 
bin/nifi.sh install dataflow

Bring Nifi UI in local
http://davebeast.beast.local:5555/nifi/

