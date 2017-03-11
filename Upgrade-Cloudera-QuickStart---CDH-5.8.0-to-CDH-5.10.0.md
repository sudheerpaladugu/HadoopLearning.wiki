> Updating Cloudera 

   sudo yum --disablerepo "\*" --enablerepo "cloudera\*" update

> Updating Python

	sudo yum install centos-release-scl # install SCL 

	sudo yum install python27 # install Python 2.7

	scl enable python27 bash 
        (Note: update /etc/profile with above command)

> Updating Scala

	Download scala 2.11 RPM (http://www.scala-lang.org/files/archive/)

	copy it to shared folder

	yum install [scala rpm]
