
#Deployment Guide (en)

#Table of Contents
* [1. About this document](#chapter_1)
* [2. Preparing the Hadoop cluster and DB server](#chapter_2)
* [3. Files used to deploy] (#chapter_3)
* [4. Asakusa Framework Deployment](#chapter_4)
* [5. Deploying the sample application and test it] (#chapter_5)
* [6. Deploying the batch application made in development environment and test it] (#chapter_6)

#<a Name="chapter_1"></a>1. About This Document
This document explains how to deploy Asakusa Framework and batch applications on the Hadoopcluster.

#<a Name="chapter_2"></a>2. Preparing the DB server and Hadoop clusters
Prepare a Hadoop cluster for deploying Asakusa framework and batch applications into.And prepare a DB server from/to which Asakusa ThunderGate (we will call it ThunderGate from here) imports and exports data.We will name this DB server database node.

Install Extractor and Collector components of ThunderGate into one of the server in HDFS cluster. Usually we install them into master node.In this document we will call the server Hadoop client node.

Befor deploying Asakusa framework, you should configure some settings on the Hadoop cluster and the database node. As for supported versions of softwares, Please refer to [[Target Platform en]] 

##2.1. Configure a Hadoop cluster environment
Please configure a Hadoop cluster environment and check its operations.

* Create new os user, ASAKUSA_USER
* Install Hadoop and start it in fully-distributed.
* Execute Hadoop's sample job as ASAKUA_USER in fully-distributed mode, and check the operation works correctly.

##2.2. Database node
Set up database node as following description and check its operation.

* Create new OS user, ASAKUSA_USER. You should use the same name for Hadoop cluster and database node.
* Install MySQL server and check its operation.
* Check you can ssh from database node to Hadoop client node as ASAKUSA_USER without inputting pass phrase.

#<a Name="chapter_3"></ a>3. Files used to deploy
You should prepare following files for deploying Asakusa framework and batch applications.

##3.1. Files needed for deploying Asakusa framework
You shuold make files for a deployment of Asakusa framework from the source code on GitHub.

To do following work, you need Maven that is the same version of it you need in development envrionment.So we recommend that you work in the development environment.

### 3.1.1. Get the source archive of Asakusa Framework
Get a source archive from the GitHub repository of Asakusa Framework (<https://github.com/asakusafw/asakusafw>)

Following is the example to get the Asakusa Framework Ver. 0.10 with wget command.
```Sh
$ wget --no-check-certificate https://github.com/asakusafw/asakusafw/zipball/0.1.0
```

###3.1.2. Building Asakusa Framework
Expand the archive. Then run install phase on the project Asakusa aggreagor pom.xml. By doing this, it builds whole Asakusa Framework modules.

Execute the build by following example. You'll see the message "BUILD SUCCESS" if you succeed.
```sh
$ unzip asakusafw-asakusafw-*.zip
$ cd asakusafw-asakusafw-*/asakusa-aggregator
$ mvn clean install -Dmaven.test.skip=true
...
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

###3.1.3. Building an arhive of Asakusa Framework for deployment
Run the assembly:single goal in the project asakusa-distribution pom.xml. It will build an archive file for the deployment into Hadoop cluster. 

Execute the build as following example. Check the message "BUILD SUCCESS" in the output.
```sh
$ cd ../asakusa-distribution
$ mvn clean assembly:single
...
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

### 3.1.4. Check the archive for deployment
Check you have the files listed below in the target directory under the asakusa-distribution. 

* 1.asakusa-distribution-${version}-prod-hc.tar.gz
    * Archive file to extract in Hadoop client node.
* 2.asakusa-distribution-${version}-prod-db.tar.gz
    * Archive file to extract in the database node.

In addition, following files will be created in target directory, but we will not use those.

* 3.asakusa-distribution-${version}-prod-cleaner.tar.gz
    * Archive file to deploy cleaning tool of Asakusa framework
* 4.asakusa-distribution-${version}-dev.tar.gz
    * Archive to install Asakusa framework development environment.

##3.2. Files needed to deploy batch applications
Application developers will create or prepare following files in development environment

* 1. ${artifactid}-batchapps-${version}.jar
    * Batch application's jar file. Created under target directory in work space after compiling batches
    * Details are in [[Application Development Guide (ja)]]. See "7.4. Batch Build" for more information.
* 2.Application common library
    * Shared libraries used by batch applications (Non-Hadoop libraries. For example, Apache Commons Lang, etc.) Only if your application needs them.
3. DDLs for tables Application use
    * DDL for application initialization. Applied to DBMS on database node.

#<a Name="chapter_4"></a>4. Asakusa Framework Deployment
Deploy Asakusa framework into Hadoop cluster and database node.

** In the remaining steps in this document, please execute commands using "ASAKUSA_USER" unless otherwise specified. **

##4.1. Deploy Asakusa framework into Hadoop client node
Deploy Asakua framework into Hadoop client node.

1. Add environment variables, HADOOP_HOME and ASAKUSA_HOME, into ASAKUSA_USER's ~/.bash_profie
```sh
export ASAKUSA_HOME="$HOME/asakusa"
export HADOOP_HOME=/usr/lib/hadoop
```
    * We suppose you use "$HOME/asakusa" for ASAKUSA_HOME in following steps.

Load the settings into current shell environment.
```sh
$ Source ~/.bash_profile
```

3. Create a directory ASAKUSA_HOME. Then extract the archive file named "asakusa-distribution-${version}-prod-hc.tar.gz" for Hadoop client node in ASAKUSA_HOME.After extracting, add execution permission to *.sh files in ASAKUSA_HOME.
```sh
$ mkdir $ASAKUSA_HOME
$ mv asakusa-distribution-*-prod-hc.tar.gz $ASAKUSA_HOME
$ cd $ASAKUSA_HOME
$ tar -xzf asakusa-distribution-*-prod-hc.tar.gz
$ find $ASAKUSA_HOME -name "*.sh" | xargs chmod u+x
```

4. Move $ASAKUSA_HOME/bulkloader/bin/bulkloader_hc_profile to $HOME
```sh
$ mv $ASAKUSA_HOME/bulkloader/bin/.bulkloader_hc_profile $HOME
```

5. Edit $HOME/.bulkloader_hc_profile to add following variables
```sh
export ASAKUSA_HOME=$HOME/asakusa
export JAVA_HOME=/usr/java/default
export HADOOP_HOME=/usr/lib/hadoop
```

6. Edit $ASAKUSA_HOME/bulkloader/conf/bulkloader-conf-hc.properties
```sh
hdfs-protocol-host=hdfs://(MASTERNODE_HOSTNAME):8020
```
    * For hdfs-protocol-host, Use the same value as fs.dfault.name in $HADOOP_HOME/conf/core-site.xml

7. Edit the log configuration files for Hadoop bulk loader. Edit $ASAKUSA_HOME/bulkloader/conf/log4j.xml to specify the log directory of your choice.
    * Do not change the log file name "${logfile.basename}.log"

8. Create a log directory specified in 7. The log directory must be writeable by ASAKUSA_USER.
```sh
$ mkdir $ASAKUSA_HOME/logs
```

##4.2. Deploy Asakusa framework to database node
Deploy Asakusa framework to database node.

1. Add the environment variable ASAKUSA_HOME to ~/.bash_profile of ASAKUSA_USER
```sh
export ASAKUSA_HOME=$HOME/asakusa
```

2. Will be reflected in the shell environment variables that you added in 1.
`` `Sh
$ Source ~ /. Bash_profile
`` `

3. Create a directory ASAKUSA_HOME, ASAKUSA_HOME archive database node under "asakusa-distribution-$ {version}-prod-db.tar.gz" Unzip.After thawing, ASAKUSA_HOME underlying execute permission to add the *. sh.
`` `Sh
$ Mkdir $ ASAKUSA_HOME
$ Mv asakusa-distribution-*- prod-db.tar.gz $ ASAKUSA_HOME
$ Cd $ ASAKUSA_HOME
$ Tar-xzf asakusa-distribution-*- prod-db.tar.gz
$ Find $ ASAKUSA_HOME-name "*. sh" | xargs chmod u + x
`` `

4. $ ASAKUSA_HOME / bulkloader / bin / .bulkloader_db_profile to go to $ HOME.
`` `Sh
$ Mv $ ASAKUSA_HOME / bulkloader / bin / .bulkloader_db_profile $ HOME
`` `

5. $ HOME / .bulkloader_db_profile edit and set the following variables to match your environment.
`` `Sh
export ASAKUSA_HOME = $ HOME / asakusa
export JAVA_HOME = / usr / java / default
`` `

6. $ ASAKUSA_HOME / bulkloader / conf / bulkloader-conf-db.properties edit and set the following properties for your environment.
`` `
hadoop-cluster.host = (HADOOP_MASTER_NODE_HOSTNAME)
hadoop-cluster.user = (ASAKUSA_USER)

import.tsv-create-dir = / var / tmp / asakusa / importer
import.extractor-shell-name = asakusa / bulkloader / bin / extractor.sh

export.tsv-create-dir = / var / tmp / asakusa / exporter
export.collector-shell-name = asakusa / bulkloader / bin / collector.sh
`` `
    * "Hadoop-cluster.host" to specify the hostname of the client node Hadoop
    * "Hadoop-cluster.user" to specify the value of ASAKUSA_USER.
    * "Import.tsv-create-dir" "export.tsv-create-dir" specifies the path to any directory.Please refer to the note in step 9.
    * "Import.extractor-shell-name" "export.collector-shell-name" $ 窶銀帰SAKUSA_HOME a client node of the Hadoop "$ HOME / asakusa" must be changed only if other than specified.
        * Extractor.sh / collector.sh absolute path, or the path specified in $ HOME relative.

7. Edit the configuration files for Hadoop bulk loader log.$ ASAKUSA_HOME/bulkloader/conf/log4j.xml Edit to specify the log directory of your choice.

8. Create a log directory specified in 7.ASAKUSA_USER log directory must be writeable.
`` `Sh
$ Mkdir $ ASAKUSA_HOME / logs
`` `

9. The 6 "import.tsv-create-dir", "export.tsv-create-dir" to create the directory specified.These directory permissions ASAKUSA_USER both users and read the user running MySQL, set the write permissions.This work is needed in the root (or using sudo), please conduct.
`` `Sh
$ Mkdir-p-m 777 / var / tmp / asakusa / importer
$ Mkdir-p-m 777 / var / tmp / asakusa / exporter
$ Chown-R mysql: mysql / var / tmp / asakusa
`` `

# <a Name="chapter_5"> </ a> 5. Sample application is deployed and tested
Asakusa Framework sample application included in the application development projects generated from the archetype provided experimental.sh run, Asakusa MapReduce was created by the application and check the sequence of actions ThunderGate.

Implementation of this chapter is optional, Asakusa Framework is made to ensure that deployed successfully, it is recommended that you perform.  
The steps in this chapter when conducting projects and applications for production from the archetype to create a separate project, we recommend that you deploy the compiled application only in the presence of a batch sample.

-------------------------------------------------------[ 5] [1] Deploying the sample application to the client node Hadoop

1. Sample application's application file "$ ASAKUSA_HOME / batchapps" put under.The following is a sample project "batchapp" batch compiled on the jar file $ HOME / work is an example of deploying an application in place.
`` `Sh
$ Mv batchapp-batchapps-*. jar $ ASAKUSA_HOME / batchapps
$ Cd $ ASAKUSA_HOME / batchapps
$ Jar-xf batchapp-batchapps-*. jar
`` `

** NOTE: ** please jar deploy target in the correct file.Deployment target file "$ {artifactId} -** batchapps **- {version}. Jar" artifact as ID after the "** batchapps **" stick jar file.

Sample projects such as "batchapp" Batch if compiled on, target file is created under the following three.

* Batchapp-{version}-sources.jar: file is not being deployed.
* Batchapp-{version}. Jar: file is not being deployed.
* ** Batchapp-batchapps-{version}. Jar **: file is being deployed.

-------------------------------------------------------[ 5] [2] Node to deploy the sample application database

1. Sample application's application file "$ ASAKUSA_HOME / batchapps" put under.Hadoop place in the same way you deploy the same files to the cluster.
`` `Sh
$ Mv batchapp-batchapps-*. jar $ ASAKUSA_HOME / batchapps
$ Cd $ ASAKUSA_HOME / batchapps
$ Jar-xf batchapp-batchapps-*. jar
`` `

2. $ ASAKUSA_HOME / bulkloader / conf / [targetname]-jdbc.properties copy the directory to create the asakusa-jdbc.properties.
`` `
$ Cp $ ASAKUSA_HOME / bulkloader / conf / [targetname]-jdbc.properties \
  $ ASAKUSA_HOME / bulkloader / conf / asakusa-jdbc.properties 
`` `

3. Create a database for the sample application.Run the following SQL against MySQL. 
`` `Mysql
DROP DATABASE IF EXISTS asakusa;
CREATE DATABASE asakusa DEFAULT CHARACTER SET utf8;
GRANT ALL PRIVILEGES ON *.* TO 'asakusa' @ 'localhost'
  IDENTIFIED BY 'asakusa' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON *.* TO 'asakusa'@'%'
  IDENTIFIED BY 'asakusa' WITH GRANT OPTION;

DROP TABLE IF EXISTS asakusa.EX1;
CREATE TABLE asakusa.EX1 (
  SID BIGINT AUTO_INCREMENT,
  VALUE INT NULL,
  STRING VARCHAR (255) NULL,
  VERSION_NO BIGINT NULL,
  RGST_DATETIME DATETIME NULL,
  UPDT_DATETIME DATETIME NULL,
  PRIMARY KEY (SID)) type = InnoDB;
DROP TABLE IF EXISTS asakusa.EX1_RL;
CREATE TABLE asakusa.EX1_RL (
  SID BIGINT PRIMARY KEY,
  JOBFLOW_SID BIGINT NULL
) Type = InnoDB;
DROP TABLE IF EXISTS asakusa.EX1_RC;
CREATE TABLE asakusa.EX1_RC (
  SID BIGINT PRIMARY KEY,
  CACHE_FILE_SID VARCHAR (45) NULL,
  CREATE_DATE DATETIME NULL
) Type = InnoDB;

TRUNCATE TABLE asakusa.EX1;
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (1,111, 'hoge1', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (2,222, 'fuga2', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (3,333, 'bar3', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (4,111, 'hoge4', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (5,222, 'fuga5', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (6,333, 'bar6', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (7,111, 'hoge7', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (8,222, 'fuga8', null, null, null);
INSERT INTO asakusa.EX1 (SID, VALUE, STRING, VERSION_NO, RGST_DATETIME, UPDT_DATETIME)
  VALUES (9,444, 'bar9', null, null, null);
End
`` `

4. ThnderGate table creation scripts to run for the management.
`` `
$ Cd $ ASAKUSA_HOME / bulkloader / sql
$ Mysql-u asakusa-pasakusa-D asakusa <create_table.sql 
$ Mysql-u asakusa-pasakusa-D asakusa <insert_import_table_lock.sql
`` `
** The database node ※ Hadoop client node if the same host, the next steps (steps 5 through Step 8) Please do not conduct.**

5. Experimental.sh hadoop_job_run for SSH script for bridge ($ ASAKUSA_HOME / experimental / bin / hadoop_job_run_ssh_bridge.sh) to copy.
`` `Sh
$ Cp $ ASAKUSA_HOME / experimental / bin / hadoop_job_run_ssh_bridge.sh \
  $ ASAKUSA_HOME / experimental / bin / hadoop_job_run.sh
`` `

6. 5 hadoop_job_run.sh edit the copy, to modify the following items.
`` `Sh
REMOTE_HADOOP_JOB_RUN_SH = $ ASAKUSA_HOME / experimental / bin / hadoop_job_run.sh
SSHPATH = / usr / bin / ssh
HCHOST = (MASTERNODE_HOSTNAME) <= Hadoop specifies the host name of the client node
HCUSER = (ASAKUSA_USER)
`` `

7. 6 hadoop_job_run.sh edited by SSH from experimental.sh for writing scripts for clean_hadoop_work bridge.
`` `Sh
$ Cp $ ASAKUSA_HOME / experimental / bin / hadoop_job_run.sh \
  $ ASAKUSA_HOME / experimental / bin / clean_hadoop_work.sh
`` `

8. 7 clean_hadoop_work.sh copied in the edit, and fix the following items.
`` `Sh
REMOTE_HADOOP_JOB_RUN_SH = $ ASAKUSA_HOME / experimental / bin / clean_hadoop_work.sh
`` `

# # 5.3. Running the Sample Application
Run the sample application deployed to verify that it works properly.

1. Run the sample application experimental.sh
`` `
$ Sh $ ASAKUSA_HOME / batchapps / ex / bin / experimental.sh
`` `

2. Experimental.sh successful completion, MySQL table "asakusa.EX1 "On the number of records contained in the value of the VALUE If successful UPDT_DATETIME has been updated.

# <a Name="chapter_6"> </ a> 6. Batch application is deployed and tested in a development environment created
Confirm the action created by the batch application deployment and development environment.Basically, "5. Deploying the sample application and tested ", but to deploy a similar procedure, check the following steps for each application there are some specific steps, please perform deployment tasks.

-------------------------------------------------------[ 6] [1] Batch application is deployed to the client node Hadoop

1. Application files batch applications "$ ASAKUSA_HOME / batchapps" put under.Here バッチアプリケーションプロジェクト "abcapp" batch compiled jar file on $ HOME / work is an example of deploying an application in place.
`` `Sh
$ Mv abcapp-batchapps-*. jar $ ASAKUSA_HOME / batchapps
$ Cd $ ASAKUSA_HOME / batchapps
$ Jar-xf abcapp-batchapps-*. jar
`` `

2. Deploy the application common library.Common library for use in batch applications (Hadoop other than that provided by the library, such as Apache Commons Lang, etc.) If you are using, jar files to $ ASAKUSA_HOME / ext / lib directory and place.Here is an example to place the Apache Commons Lang.
`` `Sh
$ Cp commons-lang-2.6.jar $ ASAKUSA_HOME / ext / lib
`` `

** Note: ** In a step intended to deploy in the correct jar files please.Deployment target file "$ {artifactId} -** batchapps **- {version}. Jar" artifact as ID after the "** batchapps **" stick jar file.

Sample projects such as "abcapp" Batch if compiled on, target file is created under the following three.

* Abcapp-{version}-sources.jar: file is not being deployed.
* Abcapp-{version}. Jar: file is not being deployed.
* ** Abcapp-batchapps-{version}. Jar **: file is being deployed.


-------------------------------------------------------[ 6] [2] Batch application is deployed to a database node

1. Application files batch applications "$ ASAKUSA_HOME / batchapps" put under.Hadoop place in the same way you deploy the same files to the cluster.
`` `Sh
$ Mv abcapp-batchapps-*. jar $ ASAKUSA_HOME / batchapps
$ Cd $ ASAKUSA_HOME / batchapps
$ Jar-xf batchapp-batchapps-*. jar
`` `

2. $ ASAKUSA_HOME / bulkloader / conf / [targetname]-jdbc.properties copy the data source used in the application (target) Create a file according to the data source definition.The following target "appdb" example to create a corresponding data source definition file.
`` `
$ Cp $ ASAKUSA_HOME / bulkloader / conf / [targetname]-jdbc.properties \
  $ ASAKUSA_HOME / bulkloader / conf / appdb-jdbc.properties 
`` `

3. Edit the file you created in the data source definition, define the database connection settings for your environment.
`` `Properties
# JDBC driver's name (required)
jdbc.driver = com.mysql.jdbc.Driver
# URL of connected data base (required)
jdbc.url = jdbc: mysql: / / dbserver / appdb
# User of connected data base (required)
jdbc.user = appuser
# Password of connected data base (required)
jdbc.password = appuser
※ The following items need not change
`` `

4. Create a database application.Are managed by the application please run the DDL.

5. Create a table ThnderGate system for information.
    * ThnderGate the Import / Export in the target table, Import / Export tables associated with processing system ("_RC `","` table name table name` _RL `" is required.
    * The DDL to create these tables, when you run the model generator on the development of key build.properties "asakusa.bulkloader.genddl" The specified path (default is application projects "target / sql / bulkloader_generated_table.sql ") is generated, but you can also use this
    * However, this is the DDL for creating a model for storing intermediate data are also included for the DDL, the DDL table in the application necessary to manage separately, we recommend that you do this.

6. $ ASAKUSA_HOME / sql / insert_import_table_lock.sql edit, WHERE clause values 窶銀・asakusa" Change the database name to use.The following is a database named "appdb" if it is an example of.
`` `Mysql
DELETE FROM IMPORT_TABLE_LOCK;
INSERT INTO IMPORT_TABLE_LOCK (TABLE_NAME) 
  SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = "appdb";
`` `

7. ThnderGate Run the script for table creation.Be performed here because it contains the SQL record by using the process of creating all the table names are stored in the database, "5. Deploying the sample application "even if carried out in this step, please be sure to conduct again.
`` `Sh
$ Cd $ ASAKUSA_HOME / bulkloader / sql
$ Mysql-u asakusa-pasakusa-D asakusa <create_table.sql
$ Mysql-u appuser-pappuser-D appdb <insert_import_table_lock.sql
`` `

8. ** ※ "5.Deploying the sample application and tested "does not implement a database node and on different hosts, and only if the client node Hadoop: **" 5.Sample application is deployed and tested, "five steps carried out step 8 ~, experimental.sh have a script for the SSH bridge.

# # 6.3. Running a batch application
Run the batch application deployment to verify that it works properly.

1. Turn on the input data for MySQL applications.

2. Experimental.sh for batch applications run.
`` `
$ Sh $ ASAKUSA_HOME / batchapps / (Batch ID) / bin / experimental.sh
`` `

3. Check the output of the MySQL tables.