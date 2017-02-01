**To change ownership of a file in HDFS:** sudo -u hdfs hadoop dfs -chown cloudera:supergroup /user/hive/warehouse/*

***

****HIVE - complex data types****
---------------------------------
CREATE TABLE complex(
c1 ARRAY<INT>,
c2 MAP<STRING, INT>,
c3 STRUCT<a:STRING, b:INT, c:DOUBLE>,
c4 UNIONTYPE<STRING,INT>
);

INSERT INTO complex VALUES (array(1, 2), map("a", 1, "b", 2), named_struct('a','a','b','1','c',1.0), create_union(1, "a", 63));
FAILED: SemanticException [Error 10293]: Unable to create temp file for insert values Expression of type TOK_FUNCTION not supported in insert/values

create a dummy table with a row to insert data in complex table like below (add CAST)
CREATE TABLE dummy(row);
INSERT INTO dummy values('test');

INSERT INTO complex select array(1, 2), map("a", 1, "b", 2), named_struct("a","a","b",1,"c",1.0), create_union(1, "a", 63) from dummy limit 1;
--We can use CAST to cast string to a data type like below
INSERT INTO complex select array(1, 2), map("a", 1, "b", 2), named_struct("a",CAST("a" AS STRING),"b",CAST('1' AS INT),"c",CAST("1.0" AS DOUBLE)), create_union(1, "a", 63) from dummy limit 1;

select * from complex; --> [1,2]	{"a":1,"b":2}	{"a":"a","b":1,"c":1.0}	{1:63}

***
