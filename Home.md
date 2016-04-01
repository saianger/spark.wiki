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



Spark Intro
1 What is Apache Spark and SparkR

Apache Spark is an open source cluster computing framework. Originally developed at the University of California, Berkeley’s AMPLab, the Spark codebase was later donated to the Apache Software Foundation that has maintained it since. Spark provides an interface for programming entire clusters with implicit data parallelism and fault-tolerance.

SparkR is an R package that provides a light-weight frontend to use Apache Spark from R. In Spark 1.6.0, SparkR provides a distributed data frame implementation that supports operations like selection, filtering, aggregation etc. (similar to R data frames, dplyr) but on large datasets. SparkR also supports distributed machine learning using MLlib.
1.1 Where to start

    Spark local mode
        Check test_windows_local.R or etl_driver.R in spark-test repo - LINK
    Spark cluster mode
        Launch spark-ec2 script in Shiny server_spark_2016-02-15 - LINK.

2 Hello Spark!
2.1 Basic example

path <- paste0(getwd(), '/iris_up.csv')
irs <- read.df(sqlContext, path = path, source = "com.databricks.spark.csv", inferSchema = "true", header = "true")
head(irs)

##   sepal_length sepal_width petal_length petal_width species int        dat
## 1          5.1         3.5          1.4         0.2  setosa   4 2016-01-29
## 2          4.9         3.0          1.4         0.2  setosa  10 2016-02-07
## 3          4.7         3.2          1.3         0.2  setosa   1 2016-02-06
## 4          4.6         3.1          1.5         0.2  setosa   2 2016-01-28
## 5          5.0         3.6          1.4         0.2  setosa   2 2016-02-06
## 6          5.4         3.9          1.7         0.4  setosa   8 2016-01-30

schema(irs)

## StructType
## |-name = "sepal_length", type = "DoubleType", nullable = TRUE
## |-name = "sepal_width", type = "DoubleType", nullable = TRUE
## |-name = "petal_length", type = "DoubleType", nullable = TRUE
## |-name = "petal_width", type = "DoubleType", nullable = TRUE
## |-name = "species", type = "StringType", nullable = TRUE
## |-name = "int", type = "IntegerType", nullable = TRUE
## |-name = "dat", type = "StringType", nullable = TRUE

## field types can be specified with schema
customSchema <- structType(
  structField("sepal_length", "double"),
  structField("sepal_width", "double"),
  structField("petal_length", "double"),
  structField("petal_width", "double"),
  structField("species", "string"),
  structField("int", "integer"),
  structField("dat", "date")
)

irsc <- read.df(sqlContext, path = path, source = "com.databricks.spark.csv", schema = customSchema, header = "true")
head(irsc)

##   sepal_length sepal_width petal_length petal_width species int        dat
## 1          5.1         3.5          1.4         0.2  setosa   4 2016-01-29
## 2          4.9         3.0          1.4         0.2  setosa  10 2016-02-07
## 3          4.7         3.2          1.3         0.2  setosa   1 2016-02-06
## 4          4.6         3.1          1.5         0.2  setosa   2 2016-01-28
## 5          5.0         3.6          1.4         0.2  setosa   2 2016-02-06
## 6          5.4         3.9          1.7         0.4  setosa   8 2016-01-30

schema(irsc)

## StructType
## |-name = "sepal_length", type = "DoubleType", nullable = TRUE
## |-name = "sepal_width", type = "DoubleType", nullable = TRUE
## |-name = "petal_length", type = "DoubleType", nullable = TRUE
## |-name = "petal_width", type = "DoubleType", nullable = TRUE
## |-name = "species", type = "StringType", nullable = TRUE
## |-name = "int", type = "IntegerType", nullable = TRUE
## |-name = "dat", type = "DateType", nullable = TRUE

2.2 Is SparkR premature?

Yes or No. If not intended to use mllib or spark streaming, the answer is probably No.

Although it is being developed actively, there can be a case where existing functions are not enough to solve a problem. For data manipulation, however, Hive (SQL-style) Query Language can be used. Or even data can be registered as a temp table using registerTempTable for querying.

# note accepted format is yyyy-mm-dd HH:mm:ss while it is mm-dd-yyyy-HH:mm-ss
df <- createDataFrame(sqlContext, data.frame(Time = c("01-16-2016-01:23:44")))
df %>% head()

##                  Time
## 1 01-16-2016-01:23:44

schema(df)

## StructType
## |-name = "Time", type = "StringType", nullable = TRUE

df$Time <- cast(df$Time, "timestamp")
df %>% head()

##   Time
## 1   NA

Here the problem can be solved using SQL expressions.

# note accepted format is yyyy-mm-dd HH:mm:ss while it is mm-dd-yyyy-HH:mm-ss
df <- createDataFrame(sqlContext, data.frame(Time = c("01-16-2016-01:23:44")))

# HiveQL
timestamp_expr <- "CAST(CONCAT(SPLIT(Time, '-')[2], '-', SPLIT(Time, '-')[0], '-', SPLIT(Time, '-')[1], ' ', SPLIT(Time, '-')[3]) AS timestamp)"

# using $
df$ts_direct <- expr(timestamp_expr)
# using mutate()
df <- df %>% mutate(ts_mutate = expr(timestamp_expr))

df %>% head()

##                  Time           ts_direct           ts_mutate
## 1 01-16-2016-01:23:44 2016-01-16 01:23:44 2016-01-16 01:23:44

schema(df)

## StructType
## |-name = "Time", type = "StringType", nullable = TRUE
## |-name = "ts_direct", type = "TimestampType", nullable = TRUE
## |-name = "ts_mutate", type = "TimestampType", nullable = TRUE

3 How to run spark-ec2
3.1 Key verbs

The Spark EC2 launching script can be found in /usr/share/spark/ec2/spark-ec2 and there are 5 main verbs (or functions).

    launch
    login
    stop
    start
    destory

3.2 Key arguments

The following arguments are currently used. For other arguments, sudo /usr/share/spark/ec2/spark-ec2 --help. Note no argument is necessary except for launch.

    key-pair
    identity-file
    ami
    region
    zone
    instance-type
    (master-instance-type)
    slaves
    delete-groups
    copy-aws-credentials

A launch example is shown below.

sudo /usr/share/spark/ec2/spark-ec2 --key-pair=SparkLaunch --identity-file=/root/.ssh/SparkLaunch.pem --ami=ami-78dade12 --region=us-east-1 --zone=us-east-1a --instance-type=r3.xlarge --slaves=2 --delete-groups --copy-aws-credentials launch spark_present

An the rest are

sudo /usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem login spark_present
sudo /usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem stop spark_present
sudo /usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem start spark_present
sudo /usr/share/spark/ec2/spark-ec2 --key-pair SparkLaunch --identity-file /root/.ssh/SparkLaunch.pem destory spark_present

4 Configuration
4.1 AMI baking

The supported AMI is Amazon Linux - R 3.2.2, Python 2.7.10, Git 2.4.3 and supporting packages/libraries are installed.

Also the following spark-related binaries are installed.

    scala
    spark
    ephemeral HDFS
    persistent HDFS
    tachyon
    ganglia
    rstudio server

4.2 Initialize SparkR app

## paths
pkg_root <- getwd()
base_path <- '/root'
cred_path <- paste0(pkg_root, "/credentials")
spark_home <- paste0(base_path, '/spark')
spark_bin <- paste0(spark_home, '/bin')
sparkr_lib <- paste0(spark_home, '/R/lib')
#hadoop_home <- paste0(spark_home, '/hadoop') # hadoop-common missing on Windows
postgresql_drv <- paste0(pkg_root, '/extra_jar/postgresql-9.3-1103.jdbc3.jar')

credentials <- tryCatch({
  cred_file <- list.files(cred_path)[list.files(cred_path) %in% "credentials.json"]
  jsonlite::fromJSON(paste0(cred_path, '/', cred_file))
}, error = function(err) {
  stop("Credentials file doesn't exist")
})

credentials$rs_prod_con_str <- paste0(credentials$rs_prod_url, '?', "user=", credentials$rs_prod_username, '&', 'password=', credentials$rs_prod_password)

## host name need to be put
spark_link <- system('cat /root/spark-ec2/cluster-url', intern=TRUE)
#spark_link <- "local[*]"

.libPaths(c(.libPaths(), sparkr_lib)) 
Sys.setenv(SPARK_HOME = spark_home) 
#Sys.setenv(HADOOP_HOME = hadoop_home) # hadoop-common missing on Windows
Sys.setenv(PATH = paste(Sys.getenv(c('PATH')), spark_bin, sep=':')) 

## AWS credentials
Sys.setenv(AWS_ACCESS_KEY_ID = credentials$aws_access_key_id)
Sys.setenv(AWS_SECRET_ACCESS_KEY = credentials$aws_secret_access_key)

library(SparkR)

# exexutor memory/cores don't need to set
# executor memory set at /root/spark/conf/spark-defaults.conf
# executor cores set at /root/spark/conf/spark-env.sh
# Sys.setenv('SPARKR_SUBMIT_ARGS'='"--packages" "com.databricks:spark-csv_2.10:1.3.0" "--executor-memory" "6G" "--total-executor-cores" "2" "sparkr-shell"')

# spark.akka.frameSize set to 128 MB but should be increased to create feature matrix as spark data frame if necessary
#Sys.setenv('SPARKR_SUBMIT_ARGS'='"--packages" "com.databricks:spark-csv_2.10:1.3.0" "--conf" "spark.akka.frameSize=512" "sparkr-shell"')

Sys.setenv('SPARKR_SUBMIT_ARGS'='"--packages" "com.databricks:spark-csv_2.10:1.3.0" "sparkr-shell"')

sc <- sparkR.init(master = spark_link,
                  sparkEnvir = list(spark.driver.extraClassPath = postgresql_drv, spark.driver.memory="20g"),
                  sparkJars = postgresql_drv) 
sqlContext <- sparkRSQL.init(sc)

5 Performance example

speed

    Pure RDD operations tends to be consistently scalable
        step: process data (dat), upload files
        in order to improve speed, the processed data is persisted in memory and disk – persist(dat, “MEMORY_AND_DISK_SER”)
        the following default config has to be dynamically allocated if multiple applications should be run in parallel
            executor (slave) memory – set at the maximum (/root/spark/conf/spark-defaults.conf)
            executor maximum number of cores – set at the maximum by default (/root/spark/conf/spark-defaults.conf)
    Further investigation should be made to identify the relationship between # slaves and file reading time
        step: read files
    The step to generate feature matrix is physically bound by the R code in the driver (master) machine
        step: generate fmat
        it is even worse to generate within Spark as crosstab() is an action verb and small number of combination limit (1,000,000)
        spark driver memory should be set enough so that feature matrix can be processed within R
            currently set at 20 GB in sparkR.init() function

