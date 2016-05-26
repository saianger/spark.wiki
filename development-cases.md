When I followed the spark quick start tutorial, I have to do:  

1) ./bin/pyspark  
2) textFile = sc.textFile("README.md")  
3) textFile.count()  

However for step 2, you have to do : textFile = sc.textFile("file:///root/spark/README.md")  

Try explicitly specify sc.textFile("file:///path to the file/"). The error occurs when Hadoop environment is set.  

SparkContext.textFile internally calls org.apache.hadoop.mapred.FileInputFormat.getSplits, which in turn uses   org.apache.hadoop.fs.getDefaultUri if schema is absent. This method reads "fs.defaultFS" parameter of Hadoop conf. If you   set HADOOP_CONF_DIR environment variable, the parameter is usually set as "hdfs://..."; otherwise "file://".  