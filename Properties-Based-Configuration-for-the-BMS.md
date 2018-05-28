NOTE: These instructions were originally posted on the [IBP Confluence site](https://ibplatform.atlassian.net/wiki/pages/viewpage.action?spaceKey=docs&title=4.0+Properties-Based+Configuration+for+the+BMS#id-4.0Properties-BasedConfigurationfortheBMS-AdditionalNotesonStockIDandSeedSourceGeneration). Going forward, we will maintain this document here.

## Introduction
Properties-based configuration is useful when configuration is set once during implementation and then never adjusted. In this way, the penalty of database queries is avoided in selecting the same data over and over. Some parts of this configuration related to rules will move to database table based configuration in future releases.

The files are provided as part of the code deliverable and will reside in each module of the BMS resident in the Tomcat webapps directory

These configuration settings are presented by module in a tabular format, with the following structure:

| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| Element subject to configuration  | Background information  | Settings that are applied in a default installation of the BMS  | Settings to be applied to CIMMYTs installation of the BMS  |

**Please Note:**
* the abbreviation **SNC** stands for **Should Not Change**.
* this document includes details for the CIMMYT configuration, as it is the first BMS installation to undergo significant customization; we anticipate that this document may be copied and used to collect configuration details for future customized installations.
* To **change from Release to CIMMYT configuration**, please change the values for the properties from default values to CIMMYT config values. To **change from CIMMYT configuration back to Release**, the CIMMYT config values need to be changed to default values. The changes need to be made in crossing.properties file for Fieldbook and Crossing Manager. The details of these files are provided in this document below under Fieldbook Config and Crossing Manager Config section.

### Future Additions
Several features under development for the Beta.11 release will be managed by configuration. Leafnode will update this document with details for the following when they become available:
Configuration to control presentation of Create Account link in login screen
Additional key code generation details related to Maize code name generation and Wheat BCIDs
Details of how the name types associated with code levels are identified.

## Middleware Config
### Purpose
Database connection properties. Only change if the database is resident on a different server from the application, the database port is different, or there are different user credentials you would like to use.

### File
This configuration file is located at:
[INSTALL_DIR]\infrastructure\tomcat\webapps\Middleware\classes\middleware.properties
(default INSTALL_DIR = C:\\BMS4\)

### Details
| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| db.host=localhost | | Localhost | |
| db.port | | 43306 | |
| db.username | | Root | |
| db.password | | | |
| db.workbench.name | | **(SNC)** workbench | |

## Workbench Config
### Purpose
This is the heart of the BMS configuration as controlled through file-based properties. In this file we configure: 
* BreedingView - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Setting-up-the-License-for-Breeding-View-Design-and-Analysis-Tools) for licensing; [information](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Running-the-Breeding-View-Analysis-Tools-Locally) on how to run Breeding View in server and local installation scenarios
* Server vs Desktop mode
* Backup/Restore **See Note**
* BMS Version
* Tomcat redirect
* Enable/disable account creation from the login screen - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-BMS-Login-Screen)
* Add a text message to the login screen - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-BMS-Login-Screen)
* Email for Forgotten Password - [detailed instructions] (https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Networking-for-BMS-4-server-installation)
* Email for Ask Support - [detailed instructions] (https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Networking-for-BMS-4-server-installation) 

- **NOTE:** enabling the Backup/Restore function is **only suitable for training installations of the BMS**. Enabling this on a production server opens up the risk of the loss of production data. Check with the IBP before activating this function on your server.

### File
This configuration file is located at:
[INSTALL_DIR]\infrastructure\tomcat\webapps\IBPWorkbench\WEB-INF\classes\workbench.properties
(default INSTALL_DIR = C:\\BMS4\)

### Details
| Configuration Item  | Details | Default Setting |
| :---                | :---    | :---            |
| bv.web.url |  | **(SNC)** [http://localhost:48080/IBPWebService/](http://localhost:48080/IBPWebService/) |
| central.password |  |  |
| central.user |  | Root |
| germplasm.browser.default.url |  | [http://localhost:48080/GermplasmStudyBrowser/main/germplasm](http://localhost:48080/GermplasmStudyBrowser/main/germplasm) |
| local.password |  | (UNUSED) |
| local.user |  | (UNUSED) |
| web.api.url |  | **(SNC)** [http://localhost:48080/IBPWebService/rest/breeding_view/ssa/save_result_summary](http://localhost:48080/IBPWebService/rest/breeding_view/ssa/save_result_summary) |
| workbench.mysqlDumpPath | Backup/Restore - backup | dbexec/bin/mysqldump |
| workbench.mysqlExePath | Backup/Restore - restore | dbexec/bin/mysql |
| workbench.version | Set by scripts and installers during build | (depends on version installed) |
| workbench.is.server.app | Indicates whether the BMS is installed on a server or on a local desktop computer | True |
| workbench.is.backup.and.restore.enabled | Indicates whether the BMS installation is configured to allow backup and restore activities. | True |
| workbench.is.single.user.only| Indicates whether the BMS installation is configured to allow multiple users. If not only admin user is enabled | True |
| workbench.is.add.program.enabled| Indicates whether the Add Programs option is available in the instance. | True |
| workbench.import.germplasm.permissible.roles | Roles who can import Germplasm | e.g ADMIN,BREEDER - need to change in both the workbench properties files |
| bms.is.web.enabled | Used by the server to know whether Breeding View is local or remote | true |


### File
There is another workbench configuration file located at:
[INSTALL_DIR]\infrastructure\tomcat\webapps\BreedingManager\WEB-INF\classes\workbench.properties
(default INSTALL_DIR = C:\\BMS4\)

### Details
| Configuration Item  | Details | Default Setting |
| :---                | :---    | :---            |
| tomcat.manager.url |  | http://localhost:48080/manager/text |
| tomcat.manager.username |  | bms-tomcat-mgr |
| tomcat.manager.password |  |  |
| workbench.version |  | 9.0 |
| workbench.import.germplasm.permissible.roles | Roles who can import Germplasm | e.g ADMIN,BREEDER - need to change in both the workbench properties files |


### Tomcat Settings ###
| tomcat.manager.url |  | **(SNC)** http://localhost:48080/manager/text |
| tomcat.manager.username |  | **(SNC)** tomcat |
| tomcat.manager.password |  | **(SNC)** tomcat |
| workbench.installation_dir | Important for saving files | C:\\BMS4 |

**Settings to customize the Login Screen**

| Configuration Item  | Details | Default Setting |
| :--- | :--- | :--- |
| workbench.enable.create.account | Sets whether the login screen includes a link to allow users to create their own BMS accounts | false |
| institute.logo.path | The place where your institution logo is found | |
| footer.message | Sets a text message to appear on the login screen | |

**SMTP Settings for Forgot password functionality – (CAREFUL – consult IBP)**

| Configuration Item  | Details | Default Setting |
| :--- | :--- | :--- |
| mail.server.host |  |  |
| mail.server.port |  | 587 |
| mail.server.protocol |  | SMTP |
| mail.server.username |  |  |
| mail.server.sender.email |  |  |
| mail.server.password |  |  |
| reset.expiry.hours |  | 24 |


## Fieldbook Config
### Purpose
In this file we configure:
* Pedigree Generation
* Seed Source/Origin String generation - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-Seed-Source-format)
* StockID generation - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-Seed-Source-format)

### File
This configuration file is located at:
[INSTALL_DIR]\infrastructure\tomcat\webapps\Fieldbook\classes\fieldbook.properties
(default INSTALL_DIR = C:\\BMS4\)

### Details
| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| upload.directory | directory where temporary uploads are held | (SNC) |
| url.program.locations | Should not change | ibpworkbench/content/ProgramLocations?programId= |
| url.program.breeding.methods | Should not change | ibpworkbench/content/ProgramMethods?programId= |
| url.germplasm.details | Should not change | ibpworkbench/maingpsb/germplasm- |
| design.runner | Allows configuration of the Design Engine | BVDesignRunner or MockDesignRunner |
| naming.rules | Rules used in the Rules Engine | RootNameGenerator,Separator,Prefix,Count,Suffix |
| preset.design.enabled.crops | Comma separated list of crop names (case sensitive) to enable preset experimental design template options for. | wheat |
| delete.old.format.temp | set this to the location of the Excel file to use |  |
| dataset.import.maximum.row.limit | The maximum number of rows that the dataset importer can process | 10000 |
| workbench.installation_dir | Workbench Installation Directory | C:\\BMS4 |


## Crossing Manager Config
### Purpose
In this file we configure:
* Crossing
* Cross name prefix generation - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Customizing-Cross-Name-Prefixes)

### File
This configuration file is located at:
[INSTALL_DIR]\infrastructure\tomcat\webapps\BreedingManager\classes\crossing.properties
(default INSTALL_DIR = C:\\BMS4\)

### Notes on Germplasm Origin String formatting

* Formats for the germplasm origin (also interchangeably called seed source or plot code) strings for newly created germplasm e.g. when advancing.
* Currently following place holders are supported in the origin format string.

*     [NAME] replaced by the name of the nursery/trial.
* [LOCATION] replaced by the value of LOCATION_ABBR (cvterm id = 8189) variable if it is present in nursery/trial settings and has a non empty value. Defaulted to empty string otherwise.
*   [SEASON] replaced by the value of SEASON_VAR (cvterm id = 8371) variable if it is present in nursery/trial settings and has a non empty value. Defaulted to current year and month in YYYYMM format otherwise.
*   [PLOTNO] replaced by the value of PLOT_NO (cvterm id = 8200) assigned to the germplasm
* [SELECTION_NUMBER] replaced by a dash ("-") + the selection number (ear/plant number) IF advancing method results in selection of multiple plants/ears per plot. Nothing is applied if all plots are selected.

All other characters in the format string are kept as is.

 **PLEASE NOTE**: If the \ character (backslash) is expected to be used as separator in between the place holder components, two of those characters must be used for a single one to appear in final output.
* e.g. [LOCATION]\\[PLOTNO] when a single backslash character is expected to be generated between location and plot number.
* This is because a single \ character is a special programming construct to mean escaping for Strings in Java programming language.

### Details
| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| pedigree.profile |  | Default | cimmyt |
| wheat.generation.level | generation levels are numeric and unlimited | 0 |  |
| default.generation.level | generation levels are numeric and unlimited | 1 |  |
| stockid.rules |  | **(SNC)** IDENTIFIER,NOTATION,SEPARATOR |  |
| hybrid.breeding.methods | # Comma separated list of breeding method ids (mid in methods table) that are considered Hybrid methods. | |
| germplasm.origin.nurseries.default | # Nurseries for all crops except wheat and maize (see below) will use the following default formats | |
| germplasm.origin.nurseries.wheat | # Format strings for Maize nurseries. These are usually customized at CIMMYT. Kept the same as defaults elsewhere. | |
| germplasm.origin.nurseries.maize| # Format strings for Wheat nurseries. These are usually customized at CIMMYT. Kept the same as defaults elsewhere. |  |
| germplasm.origin.trials.default | # Trials for all crops except wheat and maize (see below) will use the following default formats: |  |
| germplasm.origin.trials.wheat | # Format strings for Maize trials. These are usually customized at CIMMYT. Kept the same as defaults elsewhere. |  |
| germplasm.origin.trials.maize | # Format strings for Wheat trials. These are usually customized at CIMMYT. Kept the same as defaults elsewhere. |  |
| breeders.cross.id.nursery | # Format strings for breeders cross id nursery |  |
| breeders.cross.id.trial | # Format strings for breeders cross id trail |  |

For more information on how germplasm names are generated for Crosses and Advanced lines, please see [this page](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Customizing-Name-Generation-in-the-BMS).