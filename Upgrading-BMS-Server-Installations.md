## Introduction
Updates to BMS web applications are provided to fix current issues and bugs and provide new features and functionality. This document outlines options and instructions on updating included web applications for BMS. With this, you can:

* Install new versions of web applications included in your current BMS installation without needing a new setup installer.
* Backup and update your BMS database if there are changes in the schema.

Web applications that are part of BMS application suite are:

* **Workbench** - The dashboard and entry point of BMS. Contains program administration, analysis and ontology management modules.
* **List Manager** - Manages germplasm lists, crosses, germplasm queries.
* **Germplasm Study Browser** - Shows summaries and previews of Studies created in BMS
* **Fieldbook** - Where you do your nursery and trial studies and experiments
* **Dataset Importer** - For importing existing study datasets into BMS
* **Webservice** - Used for communication to Breeding View application
* **BMSAPI** - Contains RESTFul API (Applications Programming Interface) used to access BMS data.
* **Genotypic Data Management System (GDMS)** - For managing molecular marker information, genotyping data and genetic maps.

## Prerequisites
This document is written to work with version 4 of the Breeding Management System suite of applications in **single server**, **multi-server** (separate web server and database server locations) or **standalone** configurations.

Only Microsoft Windows server deployments will be detailed in this document. 
Following are the tools you need for the upgrade process:

1. A browser and a working internet connection to browse and download new web application builds.
2. A zip extractor for extracting WAR files. 7-zip is a recommendation. Download it here http://www.7-zip.org/download.html
3. MySQLWorkbench tool for database backup and for applying sql scripts. Download it here https://www.mysql.com/products/workbench/

## Summary of Steps
Here’s a quick summary of the process of updating your BMS web apps install. Following sections have detailed instructions.

1. Download the distribution containing the BMS application WAR (Web Application Archive) files here:
a. CIMMYT build: https://drive.google.com/file/d/0ByhbZdhHax8haXhGQW5XN25YMms/view
b. General release build: https://drive.google.com/file/d/0ByhbZdhHax8hWno2OHN2ekVaSjA/view
2. Stop the BMS if it is already running by stopping the BMSTomcat service.
3. Backup the current BMS application deployment folder:  C:\BMS4\infrastructure\tomcat\webapps
4. Extract the WAR files using a zip extractor application. 
5. Replace the BMS application folders in webapps directory with the ones extracted from the WAR file.
6. Upgrade the BMS database If there are new or updated database scripts that are provided.
7. Start the BMS application by starting the BMSTomcat service. 

## Extracting BMS Web Application Archives

List of web applications contained in the distribution package are:
1. BreedingManager.war
2. DatasetImporter.war
3. Fieldbook.war
4. GermplasmStudyBrowser.war
5. IBPWebService.war
6. ibpworkbench.war
7. GDMS.war
8. bmsapi.war

WAR files are just like the compressed zip files. Extract each war file using a zip extractor tool. The result should be a folder with the same name as the WAR file. This is what we copy to the BMS4 **webapps** folder.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/ExtractWAR.png)

## Starting and Stopping BMS Application
BMS can be started/stopped using the Windows services manager tool called **services.msc** or by using **BMSTomcatw.exe**. 

Here’s what **services.msc** looks like:
 
![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Services.msc.png)

The alternative is to use the **BMSTomcatw.exe** in case access to **services.msc** is restricted by your current group policy settings. **BMSTomcatw.exe** is located under `C:\BMS4\infrastructure\tomcat\bin`. Double click to launch.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Tomcat.exe.png)

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Tomcat.properties.png)
 
To stop the BMS Tomcat service, click the Stop button. The Service Status will then indicate that the Tomcat service is now stopped. You can now then proceed with updating the web applications in BMS.

Note that there are times that Windows does not properly shut down BMS when we stop the service. We can force it to close by using the Task Manager processes. Locate the Java process running the BMS  and force close it by right-click then clicking on the “End Task” like the one illustrated below:

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Bkg.process.png)

When you are done with the updates you can use **BMSTomcatw.exe** again to startup the service. Click on Start button and the service status will indicate that BMS is now up and running.

## Installing the new BMS Web Applications
Before installing the new BMS web apps make sure that the BMS Tomcat service is stopped as per instructions in previous section.

The BMS web applications that need updating are located at `C:\BMS4\infrastructure\tomcat\webapps\`

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Tomcat.stop.png)

Backup must be performed for the selected apps that needs updating so we may revert back if needed.

Delete the folder that needs replacing and copy the folder we just extracted earlier here.

## Verifying Pedigree Configuration 
Generation of pedigree information is controlled by following configuration files:

* `C:\BMS4\infrastructure\tomcat\webapps\Fieldbook\WEB-INF\classes\crossing.properties`
* `C:\BMS4\infrastructure\tomcat\webapps\BreedingManager\WEB-INF\classes\crossing.properties`
 
Open the file **crossing.properties** in a text editor (i.e. notepad) to view or edit.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/crossing.prop.png)
 
### CIMMYT Pedigree Profile

CIMMYT builds have a special setting for pedigree configuration, verify that the Fieldbook and Breeding Manager application have the correct setting. Make sure `**pedegree.profile=cimmyt**` is present in both Fieldbook and BreedingManager application property files.

### Default Pedigree Profile
Make sure `**pedegree.profile=default**` is present in both Fieldbook and BreedingManager application **crossing.properties** configuration files described above.

## Enabling Breeding View Disconnect
Breeding View Disconnect feature for server installations, is configured in Workbench application.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Breeding.view.png)
 
We need to edit the file **workbench.properties** in a text editor (i.e. notepad). The file is located here:
`**C:\BMS4\infrastructure\tomcat\webapps\ibpworkbench\WEB-INF\classes\workbench.properties**`

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/workbench.prop.png)

Change the following property values to true or add in this line if this does not exist

`workbench.is.server.app=true`
`bms.is.web.enabled=true`

## Updating BMS Database Schema
Before applying any changes to the BMS database schema, a backup of the existing databases **must** be done using MySQL administration utility tools such as the MySQL Workbench or SQLYog. In addition to that it is recommended that the BMS MySQL data file folder located at **C:\BMS4\data** be backed up as well.

Once backup is successfully done the .sql upgrade scripts provided as part of the release distribution, must be applied against appropriate BMS database in the order described.

**NOTE:** There are no database changes to be applied when upgrading from 4.0.0.BETA.4 to  4.0.0.BETA.5.

## Restarting BMS
Use the same windows service or the BMSTomcatw.exe utility described earlier, to start the BMS. Once started, launch using the Workbench URL e.g. on local machine:

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/3bf05995c7b99c642fa016795514555b18f7dca9/Login.png)