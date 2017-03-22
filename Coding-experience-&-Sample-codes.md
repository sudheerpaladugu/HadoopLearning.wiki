#### Github Code

> [Snippets and small examples demonstrating kafka features and configs] (https://github.com/gwenshap/kafka-examples)

#### To submit a SPARK job in QS VM

go to '/usr/lib/spark'

run ./sbin/start-slave.sh first spark://cloudera.quickstart:7077

run ./sbin/start-master.sh 

WARN util.Utils: Set SPARK_LOCAL_IP if you need to bind to another address

update SPARK_LOCAL_IP=<host ip> in "/usr/lib/spark/conf/spark-env.sh"


Submit a job to cluster

./bin/spark-submit --master spark://quickstart.cloudera:6066 --deploy-mode cluster --class [clsName] [jarPath] 


Submit a job as standalone

./bin/spark-submit --master spark://quickstart.cloudera:7077 --class [clsName] [jarPath] 


WARN scheduler.TaskSchedulerImpl: Initial job has not accepted any resources; 
check your cluster UI to ensure that workers are registered and have sufficient resources. Resolution below-

./bin/spark-submit --master yarn --class [clsName] [jarPath] 

### Spark & PySpark Shell commands

>  pyspark --master local --driver-memory 1G --executor-memory 1G --executor-cores 3 --num-executors 3

> spark-shell --master local --driver-memory 2G --executor-memory 2G --executor-cores 3 --num-executors 3

### How does Spark aggregate function - aggregateByKey work?

<a href="http://stackoverflow.com/questions/24804619/how-does-spark-aggregate-function-aggregatebykey-work" target="_blank">AggregateByKey Explanation</a>

<a href="https://www.edureka.co/blog/apache-spark-combinebykey-explained" target="_blank">CombineByKey Explanation - 1 </a> | <a href="https://github.com/mahmoudparsian/pyspark-tutorial/blob/master/tutorial/combine-by-key/spark-combineByKey.md" target="_blank"> CombineByKey Explanation - 2 </a>


# Sample Codes

[spark-with-python-course](https://github.com/tmcgrath/spark-with-python-course)
