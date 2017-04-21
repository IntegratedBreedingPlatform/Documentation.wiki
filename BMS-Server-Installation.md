**NOTE:** These instructions were originally posted on the [IBP](https://ibplatform.atlassian.net/wiki/display/docs/4.0+Server+Installation+Instructions) and [Leafnode] (https://leafnode.atlassian.net/wiki/display/~akhil/BMS+Server+Installation) Confluence sites. Going forward, we will maintain this document here. 

# Introduction
It is imperative to optimise the BMS post installation.  This document outlines various BMS deployment options. We can deploy the BMS in two ways. 
* **Single Server Installation** - In this scenario we install the BMS application and MySQL on the same machine.
* **Multi Server Installation** - In this scenario we install the BMS and MySQL on different machines. This is the preferred option for an enterprise deployment. Ensure a high speed network connection exists between the application and the DB server. 

# Single Server Installation
The BMS installation will by default install the application server and the database on the same machine, but can be installed on two machines. One machine hosts the BMS application which the other hosts the database i.e. MySQL. Install on a single server when one does not have access to two machines. This document will cover single machine installation. For dual machine installation, contact the Leafnode Team and we will work with you to refine the process.

## Hardware and OS
Single server installation requires a Windows based machine. In order to be performant the machine must have:
* 8-16GB of Ram
* At least 4 cores
* SSD disk. If you are using virtualised hardware make sure the IOPS provided are at least above 10,000. 

## Installation
* Download the install4J installer executable provided.
* Run the executable. This installer will install the BMS into the C:\\BMS4 directory and we recommend for now to accept this default.
* Choose the crops you would like to administer. Do not install crops you do not need, as this will consume extra computer resource. Extra crops can be installed later.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Screen%201.png)

* The installer will ask you to disable a firewall for port 48080 even if you already have. Ignore if the prompt and press OK if the port is available.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/CaptureMySQLOK.png)

* The installer will install DB schema and software.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/CreateWheat.png)

* Check that the service is running

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png)

* Access the BMS here to establish it is running - [http://localhost:48080/ibpworkbench/main/](http://localhost:48080/ibpworkbench/main/)

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/OpenBrowser.png)

##BMS Memory Settings 
Post installation navigate to the **BMSTomcatw.exe** file. This file can be found at **C:\BMS4\infrastructure\tomcat\bin\**. Please double click on the **BMSTomcatw.exe**. Note this is a wrapper around the **BMS Tomcat** service created and can be used to further configure the service.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png)

We need configure Java heap size. To do this please navigate to Java tab and increase the **maximum memory pool size** from 4096 to **6192**.

We are giving the BMS 6GB of RAM. Your decision to set the Java Heap Size must be based on machine specifications. Do not use ALL available RAM for the Java Heap, or other process will be impacted.

# Multi Server Installation
We recommend installing BMS on multiple servers. Install the BMS application on one server and MySQL database on a different one. 

If you do choose the multi server installation please leave the the MySQL installed via the BMS installer as is. This still needs to exist for the application to work. 

### BMS Server Hardware and OS
* **OS** - Currently we have to use Windows. This is because the Experimental Design requires Windows. 
* **Hardware** - At least 16GB or memory with SSD based storage. Note on virtualized hardware we are looking for as many IOPS as possible. Looking for at least 20000 IOPS from the storage device. You can use FIO to measure IOPS on your current hardware. 

## BMS Memory Settings

Post installation navigate to the **BMSTomcatw.exe** file. This file can be found at **C:\BMS4\infrastructure\tomcat\bin\**. Please double click on the **BMSTomcatw.exe**. Note this is a wrapper around the **BMS Tomcat** service created and can be used to further configure the service.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/067a70bb2442aa5de8471fa57ce2db126ddac595/Tomcat%20Service%20Configuration.png) 

We need configure Java heap size. To do this please navigate to Java tab and increase the **maximum memory pool size** from 4096 to 16384.

We are giving the BMS 16GB of ram. Thats all for the BMS application side of things. Easy :)

## MySQL Installation

### MySQL Hardware and OS
* **OS** - Windows. Linux works similarly but we are challenged in functionality for a complete Linux deploy.
* **Hardware** - At least 16GB or memory with SSD based storage. Note on virtualized hardware we are looking for as many IOPS as possible. Looking for at least 20000 IOPS from the storage device. You can use FIO to measure IOPS on your current hardware. 

Create a database.properties file which has the following details. Please note the crop database need to have the same connection details as the workbench database. 

`db.host=${db.host}`
`db.port=${db.port}`
`db.username=${db.username}`
`db.password=${db.password}`
`db.workbench.name=${db.workbench.name}`

Now navigate to the following classes and copy the newly created database.properties file into the following directories.

`C:\BMS 4\infrastructure\tomcat\bmsapi\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\BreedingManager\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\Fieldbook\WEB-INF\classes`
`C:\BMS 4\infrastructure\tomcat\ibpworkbench\WEB-INF\classes`

Restart MySQL and BMS.

## Other
### BMSTomcat startup problem

![BMSTomcat-error](https://cloud.githubusercontent.com/assets/19394293/25281759/b344bce4-2684-11e7-84db-a49d14a465db.png)

If you experience this error while starting the service, you have to remove the env variable `JAVA_HOME` and reinstall the service:
1. Run cmd prompt as administrator
1. Run `sc delete BMSTomcat` this will delete the existing BMSTomcat service.
1. Change directory to `C:\BMS4\infrastructure\tomcat\bin`
1. Run `bms-tomcat-service.bat C:\BMS4\infrastructure\tomcat C:\BMS4\jre BMSMySQL C:\BMS4` - this will reinstall the service.