###### Building Spark with Hive
### update packages
sudo yum update

### java 7 already installed
java -version  
java version "1.7.0_101"
OpenJDK Runtime Environment (amzn-2.6.6.1.67.amzn1-x86_64 u101-b00)
OpenJDK 64-Bit Server VM (build 24.95-b01, mixed mode)

### install scala-1.10.3
wget http://www.scala-lang.org/files/archive/scala-2.10.3.tgz  
tar xvf scala-2.10.3.tgz  
sudo mv scala-2.10.3 /usr/bin  
sudo ln -s /usr/bin/scala-2.10.3 /usr/bin/scala  
export PATH=$PATH:/usr/bin/scala/bin  
scala -version  
#Scala code runner version 2.10.3 -- Copyright 2002-2013, LAMP/EPFL

### build spark 1.6.0
wget http://d3kbcqa49mib13.cloudfront.net/spark-1.6.0.tgz  
tar xvf spark-1.6.0.tgz  
cd spark-1.6.0  
export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512M -XX:ReservedCodeCacheSize=512m"  
./make-distribution.sh --name spark-1.6.0-bin-hadoop2.4-hive-yarn --tgz -Pyarn -Phadoop-2.4 -Dhadoop.version=2.4.0 -Psparkr -Phive -Phive-thriftserver -DskipTests  

### the built folder can be used as the pre-built source file of spark  
