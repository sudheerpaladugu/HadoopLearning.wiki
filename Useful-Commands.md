* To change ownership of a file in HDFS: sudo -u hdfs hadoop dfs -chown cloudera:supergroup /user/hive/warehouse/

* To leave SAFE MODE Use below command
  
  sudo -u hdfs hdfs dfsadmin -safemode leave


***

* HIVE - Insert data into a complex data-types table

CREATE TABLE complex(
c1 ARRAY&lt;INT>,
c2 MAP&lt;STRING, INT>,
c3 STRUCT&lt;a:STRING, b:INT, c:DOUBLE>,
c4 UNIONTYPE&lt;STRING,INT>
);

Try to insert data - INSERT INTO complex VALUES (array(1, 2), map("a", 1, "b", 2), named_struct('a','a','b','1','c',1.0), create_union(1, "a", 63));

_**FAILED: SemanticException [Error 10293]: Unable to create temp file for insert values Expression of type TOK_FUNCTION not supported in insert/values**_

To resolve this error, create a dummy table and insert a record to dummy table

CREATE TABLE dummy(row);

INSERT INTO dummy values('test');

Now execute complex table insert query like below -

INSERT INTO complex **select** array(1, 2), map("a", 1, "b", 2), named_struct("a","a","b",1,"c",1.0), create_union(1, "a", 63) **from dummy limit 1;**

Check complex table data: Select * from complex; --> [1,2]	{"a":1,"b":2}	{"a":"a","b":1,"c":1.0}	{1:63}

--We can use CAST to cast string to a data type like below

INSERT INTO complex select array(1, 2), map("a", 1, "b", 2), named_struct("a",CAST("a" AS STRING),"b",CAST('1' AS INT),"c",CAST("1.0" AS DOUBLE)), create_union(1, "a", 63) from dummy limit 1;

***
