###Certification (just for information)

> [Cloudera quickstart VM 5.8.0 technical stack](https://www.cloudera.com/documentation/enterprise/5-8-x/topics/cloudera_quickstart_vm.html)

> [CDH 5 and Cloudera Manager 5 Requirements and Supported Versions](http://www.cloudera.com/documentation/enterprise/release-notes/topics/rn_consolidated_pcm.html)

> [CCA Spark and Hadoop Developer Certification](http://www.cloudera.com/training/certification/cca-spark.html)

> [Problem 1 & 2 : CCA175 Cloudera Certification Exam for Hadoop and Spark] 1. (https://www.youtube.com/watch?v=RzNNrDbYIt8) || 2. (https://www.youtube.com/watch?v=djqRge2kPt4)

> [Hadoop Certifications - Cloudera Certified Associate Spark and Hadoop Developer](https://www.youtube.com/playlist?list=PLf0swTFhTI8rJvGpOp-LujOcpk-Rlz-yE)

> [Build a Hadoop application](https://github.com/sudheerpaladugu/HadoopLearning/wiki/Home/_edit)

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


----------------------------------------------------------------------------

>. [Data Algorithms](https://www.safaribooksonline.com/library/view/data-algorithms/9781491906170/) | [html](https://www.safaribooksonline.com/library/view/data-algorithms/9781491906170/toc01.html) 

> [Hadoop Default Ports Quick Reference](http://blog.cloudera.com/blog/2009/08/hadoop-default-ports-quick-reference/)

> [Ports Used by Components of CDH 5](https://www.cloudera.com/documentation/enterprise/5-2-x/topics/cdh_ig_ports_cdh5.html)

> SysOut/SysErr log location - /var/log/hadoop-yarn/apps/cloudera/logs/<application_id>

> [WordCount Example PDF](https://web.stanford.edu/class/cs246/homeworks/tutorial.pdf)

> [Hadoop Online Tutorial](http://hadooptutorial.info/introduction-to-hadoop-streaming/)

> [TotalOrderPartitioner](http://blog.ditullio.fr/2016/01/04/hadoop-basics-total-order-sorting-mapreduce/) | [StackOverflow](http://stackoverflow.com/questions/25051671/totalorderpartitioner-ignores-partition-file-location)
 | [StackOverflow](http://stackoverflow.com/questions/23685734/totalorderpartitioner-in-mapreduce-example)

> [Secondary Sort Ex - 1](http://www.javamakeuse.com/2016/04/secondary-sort-example-in-hadoop-mapreduce.html)

> [Secondary Sort Ex - 2](https://www.safaribooksonline.com/library/view/data-algorithms/9781491906170/ch01.html)

>. [Good Example for Mean, Max Count etc...](http://www.slideshare.net/andreaiacono/mapreduce-34478449)

> [MAPREDUCE PATTERNS, ALGORITHMS, AND USE CASES](https://highlyscalable.wordpress.com/2012/02/01/mapreduce-patterns/)

> [Hadoop Basics III: Secondary Sort in MapReduce](http://blog.ditullio.fr/2015/12/28/hadoop-basics-secondary-sort-in-mapreduce/)

> [how-mapreduce-algorithm-works](http://www.journaldev.com/8848/how-mapreduce-algorithm-works)

> [MapReduce Algorithms - Understanding Data Joins Part 1](http://codingjunkie.net/mapreduce-reduce-joins/)

> [MapReduce Algorithms - Understanding Data Joins Part 2](http://codingjunkie.net/mapside-joins/)

> [Cloudera Quickstart VM CDH 5.4 installation (Step by Step)](https://www.youtube.com/watch?v=pmTyBL55I4E)

> [How-to: Create a Simple Hadoop Cluster with VirtualBox](http://blog.cloudera.com/blog/2014/01/how-to-create-a-simple-hadoop-cluster-with-virtualbox/)

> [Create a Simple Hadoop Cluster with VirtualBox VIDEO](https://www.youtube.com/watch?v=-YEcJquYsFo)

> ####[How-to: Install a Virtual Apache Hadoop Cluster with Vagrant and Cloudera Manager](https://blog.cloudera.com/blog/2014/06/how-to-install-a-virtual-apache-hadoop-cluster-with-vagrant-and-cloudera-manager/)

> [Extracting twitter data using flume](https://www.youtube.com/watch?v=E1w5SkE7Cco)

               ------------------------------------------ 

> [Link to Pig](https://pig.apache.org/docs/r0.7.0/piglatin_ref2.html)

> [Link to Hive](https://hive.apache.org/)

> [Link to ecosystem](http://hadooptutorial.info/)
_______________________________________________________________________________________________________________


###Sample code for CombineFileInputFormat -
>. [Enabling you for cloud and big data](http://blog.enablecloud.com/2014/05/writing-custom-hadoop-writable-and.html?m=1)

>. [Process Small Files on Hadoop Using CombineFileInputFormat (1)](
http://www.idryman.org/blog/2013/09/22/process-small-files-on-hadoop-using-combinefileinputformat-1/)

>. [StackOverflow](
http://stackoverflow.com/questions/14270317/implementation-or-combinefileinputformat-hadoop-0-20-205/14284330#14284330)

>. [CombineFileInputFormat - Mapreduce code to handle many small files](http://hadoopsupport.blogspot.com/2015/02/combinefileinputformat-mapreduce-code.html)

>. [ Mapreduce Custom input reader] (https://shrikantbang.wordpress.com/2013/10/22/hadoop-custom-input-format/)

>. [Custome Writables Example](http://hadooptutorial.info/creating-custom-hadoop-writable-data-type/) | 
 [StackOverflow](http://stackoverflow.com/questions/15810550/output-a-list-from-a-hadoop-map-reduce-job-using-custom-writable) | 
[StackOverflow](http://stackoverflow.com/questions/34679187/hadoop-mapreduce-custom-writable-static-context)


###Youtube Tutorial
>. [IT Versity for MS Students] (https://www.youtube.com/c/itversityin) 

>. [Hadoop Map Reduce Programming 101 - 02 Setup Hadoop Cloudera Quick Start VM](https://www.youtube.com/watch?v=p7uCyFfWL-c)

__________________________________________________________________________________________________________________________
###Virtual Box and Cloudera Quickstart VM Installation Tutorial

>. [Virtual Box and Cloudera Quickstart VM Installation Tutorial](https://www.youtube.com/watch?v=BeCtjd86YXo)  

>. [How to install Cloudera QuickStart VM on VMware](https://www.youtube.com/watch?v=oNQ8f2My5Hs) 


-------------------------------------
###Import OVF file to Oracle Virtual Machine - 

[To recover below error in windows 10] 
>. 1. [Go to Windows 10 BIOS] (http://www.laptopmag.com/articles/access-bios-windows-10)

>. To access your BIOS on a Windows 10 PC, you must follow these steps.
 
>. Navigate to settings. ... 

>. Select Update & security. 

>. Select Recovery from the left menu. 

>. Click Restart Now under Advanced startup. ... 

>. Click Troubleshoot. 

>. Click Advanced options. 

>. Select UEFI Firmware Settings. 

>. Click Restart. 

>. OR  (http://www.asus.com/NZ/support/FAQ/1013015) 

>. 2.  [Enable Virtualization Technology] (https://blogs.technet.microsoft.com/canitpro/2015/09/08/step-by-step-enabling-hyper-v-for-use-on-windows-10/)

[8:20:27 PM] Chakri Maganti: VD: error VERR_VD_VMDK_INVALID_HEADER
[8:23:39 PM] Chakri Maganti: Could not open the medium storage unit 'C:\BigData\Cloudera_Hadoop_VM_Files\cloudera-quickstart-vm-5.5.0-0-virtualbox-disk1.vmdk'.
VMDK: descriptor does not start as expected in 'C:\BigData\Cloudera_Hadoop_VM_Files\cloudera-quickstart-vm-5.5.0-0-virtualbox-disk1.vmdk' (VERR_VD_VMDK_INVALID_HEADER).
VD: error VERR_VD_VMDK_INVALID_HEADER opening image file 'C:\BigData\Cloudera_Hadoop_VM_Files\cloudera-quickstart-vm-5.5.0-0-virtualbox-disk1.vmdk' (VERR_VD_VMDK_INVALID_HEADER).


Result Code: 
VBOX_E_FILE_ERROR (0x80BB0004)
Component: 
ApplianceWrap
Interface: 
IAppliance {8398f026-4add-4474-5bc3-2f9f2140b23e}

---------------------------------------------------------------------------------------------------------
Share Windows folder with Oracle Virtual box - Linux box
>1 -Create a folder Windows - WIN_Cloudera

>. Select this folder in Oracle Virtual Box - Settings - Shared Folder 

>. Choose Auto Mount and Permanent

>2-Login to Linux

>.mkdir /home/cloudera/WIN_Cloudera

>.chmod 777 WIN_Cloudera

>. Mount WIN_Cloudera with Windows folder

>. sudo mount -t vboxsf WIN_Cloudera /home/cloudera/WIN_Cloudera


Oracle Virtual Machine Docs
------------------------------------------
> ###Hide/show Menubar

Well, try to press HostKey + <HOME> and after that the Arrow Down key. This will show you the file menu. You can switch to other menus using the left/right arrow keys.

(https://www.youtube.com/watch?v=WURCmarofh8&feature=youtu.be)

===============================================================
#Administration Docs
> [Chapter 1. Setting Up Hadoop Cluster – from Hardware to Distribution](https://www.packtpub.com/mapt/book/Big-Data-and-Business-Intelligence/9781783281718/1)

> [Hadoop Cluster Setup: How to Get Started](https://blog.udemy.com/hadoop-cluster-setup/)

> [Hadoop Interview Questions -Setting Up Hadoop Cluster](http://www.edureka.co/blog/interview-questions/hadoop-interview-questions-hadoop-cluster/)

> [General Interview Questions](http://www.edureka.co/blog/interview-questions/)

==================================================================

> [Red Hat / CentOS: Check / List Running Services](http://www.cyberciti.biz/faq/check-running-services-in-rhel-redhat-fedora-centoslinux/)

##Sqoop##
> Note:- Make sure 'Safe mode is OFF'- "hadoop dfsadmin -safemode leave" to execute below commands otherwise process will throw "Socket Timedout Exception and Server is not running yet"

> sqoop import --connect jdbc:mysql://localhost/retail_db --table departments -m1 --username root --password cloudera --hbase-table 'hb_departments' --column-family 'Departments'

> sudo sqoop import --connect jdbc:mysql://localhost/retail_db --table orders --hbase-table hb_orders --hbase-row-key order_id --column-family hb_orders --hbase-create-table --username root --password cloudera

> sqoop import --connect jdbc:mysql://localhost/retail_db --username root --password cloudera -m 5 --target-dir /user/cloudera/sqldata/retail_db/orders --query 'select department_id,department_name from departments WHERE department_id > 3 AND $CONDITIONS' --split-by 'department_id'

> [Difference between Pig and Hive-The Two Key Components of Hadoop Ecosystem](https://www.dezyre.com/article/difference-between-pig-and-hive-the-two-key-components-of-hadoop-ecosystem/79)

> [Step by step guide for Sqoop incremental imports | MySQL to Hive | Incremental updates in hive](http://www.yourtechchick.com/hadoop/hive/step-step-guide-sqoop-incremental-imports/)

=====================================================
##Cloudera Quickstart VM commandline

>. [Starting services](http://www.cloudera.com/documentation/enterprise/5-4-x/topics/cdh_ig_services_stop.html)



## Commands ##
>. To load an external file from spark-shell simply do - ( :load PATH_TO_FILE )