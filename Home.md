Welcome to the softwareinstallation wiki!

Bootstrap Installation
https://www.youtube.com/watch?v=KUJoC6mvlhg

I downloaded and installed as below
git clone https://github.com/twbs/bootstrap.git
npm install bootstrap

Bootstrap getting Started..
https://getbootstrap.com/docs/3.3/getting-started/
==================
Cover image for Getting Started with Bootstrap 4 for Web Development
Getting Started with Bootstrap 4 for Web Development
by Silvio Moreto

Start from Chapter 2 : Creating a Solid Scaffolding
===================================================

I tried the below to learn bootstrap
https://www.youtube.com/watch?v=GU6EWzBGo64

==========================================

Install VisualStudio
https://code.visualstudio.com/docs/?dv=linux64_deb

do complete angularjs project
https://code.visualstudio.com/docs/nodejs/angular-tutorial

git cloned
https://github.com/guylabs/angular-spring-data-rest-sample

Install bower
https://tecadmin.net/install-bower-on-ubuntu/#

Install nodejs
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

Learning node
https://docs.npmjs.com/getting-started/installing-npm-packages-locally
https://www.tutorialspoint.com/nodejs/nodejs_callbacks_concept.htm
https://davidwalsh.name/tutorials/nodejs
node mysql
https://www.codediesel.com/nodejs/querying-mysql-with-node-js/
https://www.youtube.com/watch?v=PyJz-E4FKJI
http://blog.chapagain.com.np/node-js-express-mysql-simple-add-edit-delete-view-crud/
https://appdividend.com/2018/01/21/angular-5-crud-tutorial-example-scratch/

Dockerize a Spring Boot application
https://thepracticaldeveloper.com/2017/12/11/dockerize-spring-boot/

Applying Gamification to Sonar (SonarQube) to encourage developers to pay the Technical Debt.
https://thepracticaldeveloper.com/code-quality-game/

HOW TO BE A GOOD SOFTWARE ARCHITECT IN AN AGILE ENVIRONMENT
https://thepracticaldeveloper.com/2015/11/29/architecture-and-agile-a-plan/

https://thepracticaldeveloper.com/2016/02/06/test-coverage-analysis-for-your-spring-boot-app/

How to Install Oracle VirtualBox 5.2 on Ubuntu 17.10/16.04, Debian 9/8 
https://tecadmin.net/install-oracle-virtualbox-on-ubuntu/

https://docs.docker.com/machine/install-machine/#how-to-uninstall-docker-machine
https://docs.docker.com/get-started/#recap-and-cheat-sheet
https://docs.docker.com/get-started/part2/

Install docker compose
https://github.com/docker/compose/releases/

curl -L https://github.com/docker/compose/releases/download/1.20.0-rc1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose


my docker admin user - 

Username:guru
Password:guru
Confirm password:guru
Full name:yogananda
E-mail address:vidguru1008@gmail.com

Install Docker
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

How to run Jenkins with docker?
https://emilwypych.com/2017/10/29/how-to-run-jenkins-with-docker/

Could not find jenkins_home folder in Ubuntu after downloading the Docker Jenkins Image
https://stackoverflow.com/questions/39970891/could-not-find-jenkins-home-folder-in-ubuntu-after-downloading-the-docker-jenkin

Install mesos - Deploy a Mesos Cluster with 7 Commands Using Docker
https://medium.com/@gargar454/deploy-a-mesos-cluster-with-7-commands-using-docker-57951e020586
https://blog.couchbase.com/docker-apache-mesos-marathon/

 An Introduction to Mesosphere
https://www.digitalocean.com/community/tutorials/an-introduction-to-mesosphere


Step 2: Start the ZooKeeper container.
docker run -d \
-p 2181:2181 \
-p 2888:2888 \
-p 3888:3888 \
garland/zookeeper

Step 3: Start Mesos Master
docker run --net="host" \
-p 5050:5050 \
-e "MESOS_HOSTNAME=${HOST_IP}" \
-e "MESOS_IP=${HOST_IP}" \
-e "MESOS_ZK=zk://${HOST_IP}:2181/mesos" \
-e "MESOS_PORT=5050" \
-e "MESOS_LOG_DIR=/var/log/mesos" \
-e "MESOS_QUORUM=1" \
-e "MESOS_REGISTRY=in_memory" \
-e "MESOS_WORK_DIR=/var/lib/mesos" \
-d \
garland/mesosphere-docker-mesos-master


Install mesos
https://archive.apache.org/dist/mesos/

Install mysql
https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04

connect to mysql
sudo mysql --password

Install mysql workbench

sudo apt-get install mysql-workbench

From Search computer in ubuntu - search mysql and execute mysqlworkbench

Bookstore schemas

https://github.com/tamaslang/book-inventory-boot

https://github.com/amira-mo7amd/Book-Store/blob/master/BookStore/BookStore_Schema

Installed maven from ...
https://www.vultr.com/docs/how-to-install-apache-maven-on-ubuntu-16-04


Installed STS from 
http://harishshan.blogspot.in/2014/05/install-spring-tool-suite-on-ubuntu.html
https://spring.io/tools/sts/all

Install Eclipse neon in ubuntu 
https://linuxhint.com/install-eclipse-neon-ubuntu/

PySpark installation and documention
http://www.bogotobogo.com/Hadoop/BigData_hadoop_Apache_Spark_PySpark.php

Jyputer installation
http://www.bogotobogo.com/python/IPython/IPython_Jupyter_Install_iPython_Notebook_Matplotlib_Publishing_it_to_Github.php#Jupyter-Install-pip

install local - 
eclipse tar - /home/vidguru/softwares
/usr/sbin/eclipse

workspace - /usr/local/src/workspace

Starting eclipse

vidguru@guru:/usr/sbin/eclipse$ sudo su
[sudo] password for vidguru: 
root@guru:/usr/sbin/eclipse# ./eclipse 

============================================================

Integrate git with eclipse neon
--------------------------------

https://www.youtube.com/watch?v=ptK9-CNms98

========================================================
Install scala IDE plugin neon

https://www.youtube.com/watch?v=THO0WLlmvVg
http://scala-ide.org/download/current.html

Used below url to install new softwares
 http://download.scala-ide.org/sdk/lithium/e47/scala212/stable/site 

========================================================
Commit file from local to git
-----------------------------
https://www.youtube.com/watch?v=riRuOSswRxA

-----------------------------------------------------

Install Cassandra
http://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/install-cassandra-on-ubuntu-16-04-and-run-a-single-node-cassandra-cluster-on-ubuntu.html

sudo service cassandra start
sudo service cassandra stop
sudo service cassandra status

Need to use below site to install cassandra
https://howtoprogram.xyz/2017/02/04/install-cassandra-ubuntu-16-04-lts-xenial-xerus/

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

Nifi Reference guide
https://nifi.apache.org/docs.html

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

Downloaded Hue from 
https://github.com/cloudera/hue/downloads/
present in local /home/guru/hue-2.1.0

Hue tarball installation
http://archive.cloudera.com/cdh/3/hue/manual.html#_restart_your_hadoop_cluster

tutorial
http://www.bogotobogo.com/Hadoop/BigData_hadoop_Hue_Install_On_Ubuntu_16_04.php

http://gethue.com/how-to-build-hue-on-ubuntu-14-04-trusty/

Tutorial
http://gethue.com/category/tutorial/

How to configure Hue for your Hadoop cluster
http://gethue.com/how-to-configure-hue-in-your-hadoop-cluster/


Nifi - Kafka integration

sample http file 
http://files.grouplens.org/datasets/movielens/ml-100k-README.txt
https://blogs.apache.org/nifi/entry/integrating_apache_nifi_with_apache

Zepplin install

wget http://www.apache.org/dyn/closer.cgi/zeppelin/zeppelin-0.7.3/zeppelin-0.7.3-bin-all.tgz

quick start
https://zeppelin.apache.org/docs/0.6.0/install/install.html#downloading-binary-package

https://zeppelin.apache.org/docs/0.6.0/install/install.html#starting-apache-zeppelin-with-command-line

Start Zeppelin

bin/zeppelin-daemon.sh start

Login Zeppelin
http://davebeast.beast.local:8080/#/

Log present in guru@davebeast:~/zeppelin-0.7.3-bin-all/logs$ tail -f zeppelin-guru-davebeast.beast.local.log

Installing Spark
https://www.dezyre.com/apache-spark-tutorial/apache-spark-installation-tutorial

Starting Spark
root@davebeast:/home/guru/spark-2.2.0-bin-hadoop2.7# ./sbin/start-master.sh
spark://davebeast.beast.local:7077

configuring Zeppelin for spark
https://zeppelin.apache.org/docs/0.6.0/interpreter/spark.html

Follow below to learn Zeppelin for Spark
https://zeppelin.apache.org/docs/0.6.0/quickstart/tutorial.html


AWS 
guru-$Oranges1975-accountid-441080537535