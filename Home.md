Shiny server spark 2016-01-29

- Spark 1.6.0 (Pre-built for Hadoop 2.6 or later) is installed in /usr/share/spark/
- Open JDK 7 is installed
- R 3.2.2 (for SparkR, library(SparkR, lib.loc = "/usr/share/spark/R/lib"))
- Python 2.7.6 (for Spark REPL, /usr/share/spark/bin/pyspark)

Shiny server spark 2016-02-01

- SparkLaunch key pair identity file in /root/.ssh/SparkLaunch.pem (chmod 400) <Not NVirginia>
- Cluster created using default Spark AMI (ami-5bb18832) <failed with existing AMI>
- RStudio Server installed by default (http://hostname:8787)
- Standalone cluster monitoring (http://hostname:8080)
- source: http://blog.sparkiq-labs.com/2015/11/10/launch-apache-spark-on-aws-ec2-and-initialize-sparkr-using-rstudio/

## Spark AMI: ami-5bb18832 is launched
# RStudio is installed by default (http://hostname:8787)
# status monitor (http://hostname:8080)
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem --region us-east-1 --instance-type m3.large --slaves 1 --copy-aws-credentials launch test_cluster

## get master hostname
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem get-master test_cluster

## login to master
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem login test_cluster

## pyspark and sparkR
# upon logged in
spark/bin/pyspark
spark/bin/sparkR

############## specific AMI image doesn't work currently ##############
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem --ami ami-37200d5d --master-instance-type m3.large --instance-type m3.large --slaves 1 --vpc-id vpc-7cecc319 --subnet-id subnet-0759de2c --zone us-east-1a --copy-aws-credentials launch test_cluster


/usr/share/spark/ec2/spark-ec2 --key-pair=SparkLaunch --identity-file=/root/.ssh/SparkLaunch.pem --ami=ami-78dade12 --region=us-east-1 --zone=us-east-1a --instance-type=r3.xlarge --slaves=2 --delete-groups --copy-aws-credentials launch test_cluster
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem stop test_cluster
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem start test_cluster
/usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem destroy test_cluster
http://host-name:8787 <-- RStudio
http://host-name:8080 <-- Cluster Monitor
http://host-name:5080/ganglia/ <-- like Windows Task Master
$ sudo rstudio-server stop
$ sudo rstudio-server start
$ sudo rstudio-server restart
