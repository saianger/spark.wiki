When I followed the spark quick start tutorial, I have to do:  

1) ./bin/pyspark  
2) textFile = sc.textFile("README.md")  
3) textFile.count()  

However for step 2, you have to do : textFile = sc.textFile("file:///root/spark/README.md")  

Try explicitly specify sc.textFile("file:///path to the file/"). The error occurs when Hadoop environment is set.  

SparkContext.textFile internally calls org.apache.hadoop.mapred.FileInputFormat.getSplits, which in turn uses   org.apache.hadoop.fs.getDefaultUri if schema is absent. This method reads "fs.defaultFS" parameter of Hadoop conf. If you   set HADOOP_CONF_DIR environment variable, the parameter is usually set as "hdfs://..."; otherwise "file://".  

## Command for creating instances
/usr/share/spark/ec2/spark-ec2 --key-pair=SparkLaunch --identity-file=/root/.ssh/SparkLaunch.pem --ami=ami-d533d7b8 --region=us-east-1 --zone=us-east-1a --instance-type=r3.2xlarge --slaves=7 --hadoop-major-version=yarn --additional-tags=Costs:BMW-Mini,Provisioning:Development,Purpose:ANALYTICS,Stage:Development --delete-groups --copy-aws-credentials launch BMW-Mini

## In order to access s3, you need to setup keys
export AWS_ACCESS_KEY_ID=<your access>  
export AWS_SECRET_ACCESS_KEY=<your secret>