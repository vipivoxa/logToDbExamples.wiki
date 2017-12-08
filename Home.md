Welcome to the logToDbExamples wiki!

DB appender use examples. DB Oracle. 
Prior to run you have to place ojdbc jar into the project classpath. I have used ojdbc7.jar and placed it in /libs directory.

* logback
* log4j
* log4j2

### logback
Logback uses logback.xml configuration file. Change connectionSource url, usr and password. 
Logback requires that logging tables are created prior to run. Oracle sql script is found in /files/oracle.sql

Run DummyJava Main method to test logback logging to DB.

### log4j 
log4j uses log4j.properties_orig configuration file. Change DB.URL, DB.user, DB.password. 
Log is written to msg_log table. So create it before a run. 

`CREATE TABLE msg_log(`
   		 `user_id         VARCHAR2(255)`
   		`,obj			 VARCHAR2(2000)`
  		`,msg             VARCHAR2(2000)`
  		`,msg_type        VARCHAR2(10)`
  		`,msg_level       VARCHAR2(10)  	`
  		`,creation_date   DATE DEFAULT SYSDATE`
 		`,log_date        VARCHAR2(255)`
		`); `

Run DummyJava2 Main method to test log4j2 logging to DB.

### log4j2
log4j2 uses log4j2.xml_orig configuration file. DummyJava3ConnFak class get the DB connection. Change DummyJava3ConnFak's final strings USR, PWD and DB_CONN_STR accordingly to your env.

Log is written to msg_log table. So create it before a run. 

`CREATE TABLE msg_log(`
   		 `user_id         VARCHAR2(255)`
   		`,obj			 VARCHAR2(2000)`
  		`,msg             VARCHAR2(2000)`
  		`,msg_type        VARCHAR2(10)`
  		`,msg_level       VARCHAR2(10)  	`
  		`,creation_date   DATE DEFAULT SYSDATE`
 		`,log_date        VARCHAR2(255)`
		`); `

Run DummyJava3 Main method to test log4j2 logging to DB.


