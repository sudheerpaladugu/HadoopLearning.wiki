####>>> --------------- >>check the links under - Pages for other Hadoop URLs  -->>> here-->>--->>>>>>>>>>>>>>>>>>

###Scala 

####Scala Eclipse Editor samples

> [Scala-module-dependency-sample](https://github.com/scala/scala-module-dependency-sample)

> [Scala with Maven](http://docs.scala-lang.org/tutorials/scala-with-maven.html)

> [Using Scala IDE on Maven projects](http://scala-ide.org/docs/tutorials/m2eclipse/)

####Scala Eclipse Editor samples End

> [Cloudera QSt VM upgrade latest version of JDK](https://community.cloudera.com/t5/Hadoop-101-Training-Quickstart/In-Cloudera-Quickstart-VM-how-to-upgrade-latest-version-of-JDK/td-p/44652)

> [Programming Scala PDF](http://ccfit.nsu.ru/~den/Scala/programming_in_scala_2nd.pdf) | (http://pdf.th7.cn/down/files/1508/Programming%20Scala,%202nd%20Edition.pdf)

> [Scala 2.11 Github Link](https://github.com/deanwampler/prog-scala-2nd-ed-code-examples)

> [Scala Language Specification](http://www.scala-lang.org/files/archive/spec/2.11/)

> [IntelliJ ScalaTest](http://www.scalatest.org/user_guide/using_scalatest_with_intellij)

> [IntelliJ Plugin](http://www.scalatest.org/user_guide/using_scalatest_with_eclipse)

> [Scala Test](http://www.scalatest.org/user_guide)

> [SBT Docs](http://www.scala-sbt.org/0.13/docs/Hello.html)

> [Transformations example](https://www.safaribooksonline.com/library/view/learning-spark/9781449359034/ch04.html)

> [Cloudera Spark Example code](http://blog.cloudera.com/blog/2014/04/how-to-run-a-simple-apache-spark-app-in-cdh-5/)

>  [page 2](https://www.cloudera.com/documentation/enterprise/5-5-x/topics/spark_develop_run.html#wordcount__section_iz2_vbb_h5)

>  [page 3](https://blog.cloudera.com/blog/2015/08/how-apache-spark-scala-and-functional-programming-made-hard-problems-easy-at-barclays/)

> [Scala documentation](http://www.scala-lang.org/documentation/)

> [Eclipse Scala Plugin](https://github.com/spark-in-action/scala-archetype-sparkinaction)

> [Programming in Scala Book](https://doc.argcv.com/scala/Programming.in.Scala.2ed.pdf) | [How to start developing with Scala App using Eclipse](http://freecontent.manning.com/wp-content/uploads/how-to-start-developing-spark-applications-in-eclipse.pdf)

> [Programming Scala](http://pdf.th7.cn/down/files/1508/Programming%20Scala,%202nd%20Edition.pdf)

###Spark

> [Spark Guide](http://www.cloudera.com/documentation/enterprise/latest/topics/spark.html)

> #####[Sample Code Repositories](http://www.cloudera.com/developers/sample-code.html)

> [Spark 2.0 - Introduction to Spark 2.0 - Part 1 : Spark Session API](http://blog.madhukaraphatak.com/introduction-to-spark-two-part-1/)

> [How to use SparkSession in Apache Spark 2.0](https://databricks.com/blog/2016/08/15/how-to-use-sparksession-in-apache-spark-2-0.html)

> [SparkSession — The Entry Point to Spark SQL](https://jaceklaskowski.gitbooks.io/mastering-apache-spark/content/spark-sql-sparksession.html)

> [Apache Spark 2.0 API Improvements: RDD, DataFrame, Dataset and SQL](http://www.agildata.com/apache-spark-2-0-api-improvements-rdd-dataframe-dataset-sql/)

> ####Streaming (Executor -> Receiver)

  . We will need to start a socket with a port '9999' to test Scala streaming app

  . Open terminal/command line and then type 'nc -lk 9999', as an Executor (socket text stream)

  . Then start Scala streaming app, as a Receiver (stream=ssc.socketTextStream("localhost", 9999))
 
  . Spark Context should be created with two local threads (new SparkContext("local[2]","App")) in this case
  
  . "local[2]" - 1 JVM will be dedicated for receiver and another will be available for processing


> [ Configure Hive Metastore ](https://www.cloudera.com/documentation/enterprise/5-6-x/topics/cdh_ig_hive_metastore_configure.html)

> [Spark Development using SBT in IntelliJ](https://leveragebigdata.wordpress.com/2016/12/09/spark-development-using-sbt-in-intellij/)

> [Installing Scala SBT](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Linux.html)

> [ SPARK SBT Example](https://github.com/dportabella/spark-examples)

> [ SPARK Maven Central ](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.apache.spark%22)

> [SPARK API](http://spark.apache.org/docs/latest/api.html)

> [Spark Installation](http://www.cloudera.com/documentation/cdh/5-1-x/CDH5-Installation-Guide/cdh5ig_spark_configure.html)

> [Running first Spark App](https://www.cloudera.com/documentation/enterprise/5-6-x/topics/spark_first.html)

> [Spark docs](http://spark.apache.org/docs/latest/programming-guide.html)

