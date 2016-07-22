**NOTE:** These instructions were originally posted on the [IBP](https://ibplatform.atlassian.net/wiki/display/docs/4.0+Server+Installation+Instructions) and [Leafnode] (https://leafnode.atlassian.net/wiki/display/~akhil/BMS+Server+Installation) Confluence sites. Going forward, we will maintain this document here. 

# Introduction
It is imperative to optimise the BMS post installation.  This document outlines various BMS deployment options. We can deploy the BMS in two ways. 
* **Single Server Installation** - In this scenario we install the BMS application and MySQL on the same machine.
* **Multi Server Installation** - In this scenario we install the BMS and MySQL on different machines. This is the preferred option for an enterprise deployment. Ensure a high speed network connection exists between the application and the DB server. 

# Single Server Installation
The BMS installation will by default install the application server and the database on the same machine, but can be installed on two machines. One machine hosts the BMS application which the other hosts the database i.e. MySQL. Install on a single server when one does not have access to two machines. This document will cover single machine installation. For dual machine installation, contact the Lafnode Team and we will work with you to refine the process.

## Hardware and OS
Single server installation requires a Windows based machine. In order to be performant the machine must have:
* 16GB of Ram
* At least 4 cores
* SSD disk. If you are using virtualised hardware make sure the IOPS provided are at least above 15,000. The more the better. We try to look for systems above 20,000.

## Installation
* Download the install4J installer executable provided.
* Run the executable. This installer will install the BMS into the C:\\BMS4 directory and we recommend for now to accept this default.
* Choose the crops you would like to administer. For CIMMYT, wheat will be first selected. Maize is an option as well. Do not install crops you do not need, as this will consume extra computer resource. Extra crops can be installed later.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Screen%201.png)

* The installer will ask you to disable a firewall for port 48080 even if you already have. Ignore if the prompt and press OK if the port is available.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/CaptureMySQLOK.png)

* The installer will install DB schema and software.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/CreateWheat.png)

* The installer will ask if you want to start the BMS - **DO NOT SELECT THIS CHECKBOX!** The Tomcat Web Server should be now running as a service. This is a redundant option we will remove from the installer.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/DoNotClick.png)

* Check that the service is running

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png)

* Access the BMS here to establish it is running - [http://localhost:48080/ibpworkbench/main/](http://localhost:48080/ibpworkbench/main/)

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/OpenBrowser.png)

##BMS Memory Settings 
Post installation navigate to the **BMSTomcatw.exe** file. This file can be found at **C:\BMS4\infrastructure\tomcat\bin\**. Please double click on the **BMSTomcatw.exe**. Note this is a wrapper around the **BMS Tomcat** service created and can be used to further configure the service.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png)

We need configure Java heap size. To do this please navigate to Java tab and increase the **maximum memory pool size** from 4096 to **8192**.

We are giving the BMS 8GB of ram. Thats all for the BMS application side of things. Easy :)

## Optimize MySQL
A standard MySQL installation is poorly configured. We must configure MySQL ini file post installation. Use https://tools.percona.com/ to configure MySql server according to you sever specifications. This is a good starting point for MySQL setting. Once done please replace your my.ini file (C:\BMS4\infrastructure\mysql) with the configuration provided. Be careful and make sure you do not overwrite and critical setting such as **datadir** and the **port** used. 
Please note you will need to append extra setting which are listed below.

`innodb_lock_wait_timeout=10000`
`transaction_isolation = READ-COMMITTED`
`innodb_flush_log_at_trx_commit=2`
`innodb_locks_unsafe_for_binlog = 1`

Once you have configured your my.ini file please restart mysql. Please also download and install MySQL Tuner https://github.com/pmachapman/mysqltuner/. Please note you will need to optimise MySQL on a regular basis.

Restart the BMS and profit.

# Multi Server Installation
We recommend installing BMS on multiple servers. Install the BMS application on one server and MySQL database on a different one. 

If you do choose the multi server installation please leave the the MySQL installed via the BMS installer as is. This still needs to exist for the application to work. 

### BMS Server Hardware and OS
* **OS** - Currently we have to use Windows. This is because the Experimental Design requires Windows. 
* **Hardware** - At least 16GB or memory with SSD based storage. Note on virtualized hardware we are looking for as many IOPS as possible. Looking for at least 20000 IOPS from the storage device. You can use FIO to measure IOPS on your current hardware. 

## BMS Memory Settings

Post installation navigate to the **BMSTomcatw.exe** file. This file can be found at **C:\BMS4\infrastructure\tomcat\bin\**. Please double click on the **BMSTomcatw.exe**. Note this is a wrapper around the **BMS Tomcat** service created and can be used to further configure the service.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png)G 

We need configure Java heap size. To do this please navigate to Java tab and increase the **maximum memory pool size** from 4096 to 16384.

We are giving the BMS 16GB of ram. Thats all for the BMS application side of things. Easy :)

## MySQL Installation

### MySQL Hardware and OS
* **OS** - Windows. Linux works similarly but we are challenged in functionality for a complete Linux deploy.
* **Hardware** - At least 16GB or memory with SSD based storage. Note on virtualized hardware we are looking for as many IOPS as possible. Looking for at least 20000 IOPS from the storage device. You can use FIO to measure IOPS on your current hardware. 

### Post Installation Steps
A standard MySQL installation is poorly configured. We must configure MySQL ini file post installation. Use https://tools.percona.com/ to configure MySql server according to you sever specifications. This is a good starting point for MySql setting. Once done please replace you my.ini file (C:\BMS 4\infrastructure\mysql) with the configuration provided. 

Please note you will need to append additional setting which are listed below.

`innodb_lock_wait_timeout=10000`
`transaction_isolation = READ-COMMITTED`
`innodb_flush_log_at_trx_commit=2`
`innodb_locks_unsafe_for_binlog = 1`

Note I am assuming that the MySQL server is only being used for BMS. If you are using a shared MySQL we will leave it up to the DBA to come up with the right configuration settings for your needs.

Restart the server and copy over all database created on the local MySQL installed by the BMS.

Create a database.properties file which has the following details. Please note the crop database need to have the same connection details as the workbench database. 

`db.host=${db.host}`
`db.port=${db.port}`
`db.username=${db.username}`
`db.password=${db.password}`
`db.workbench.name=${db.workbench.name}`

Now navigate to the following classes and copy the newly created database.properties file into the following directories.

`C:\BMS 4\infrastructure\tomcat\bmsapi\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\BreedingManager\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\DatasetImporter\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\Fieldbook\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\GermplasmStudyBrowser\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\IBPWebService\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\ibpworkbench\WEB-INF\classes`

Restart MySQL and BMS and profit.

### Install MySQL Tuner
A database needs to be maintained. We recommend installing http://mysqltuner.com/ and running the application on a regular basis.