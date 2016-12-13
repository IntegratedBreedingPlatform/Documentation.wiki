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
C:\\BMS4\infrastructure\tomcat\webapps\Middleware\classes\middleware.properties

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
* BreedingView
* Server vs Desktop mode
* Backup/Restore* 
* BMS Version
* Tomcat redirect
* Enable/disable account creation from the login screen - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-BMS-Login-Screen)
* Add a text message to the login screen - [detailed instructions](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-BMS-Login-Screen)
* Email for Forgotten Password - [detailed instructions] are included in the Additional Steps for BMS 4 Server Installation (https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Additional-steps-for-BMS-4-server-installation)
* Email for Ask Support [detailed instructions] are included in the Additional Steps for BMS 4 Server Installation (https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Additional-steps-for-BMS-4-server-installation)

- **NOTE:** enabling the Backup/Restore function is **only suitable for training installations of the BMS**. Enabling this on a production server opens up the risk of the loss of production data. Check with the IBP before activating this function on your server.

### File
This configuration file is located at:
C:\\BMS4\infrastructure\tomcat\webapps\IBPWorkbench\classes\workbench.properties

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
| tomcat.manager.url |  | **(SNC)** http://localhost:48080/manager/text |
| tomcat.manager.username |  | **(SNC)** tomcat |
| tomcat.manager.password |  | **(SNC)** tomcat |
| workbench.installation_dir | Important for saving files | C:\\BMS4 |

**Settings to customize the Login Screen**

| Configuration Item  | Details | Default Setting |
| :--- | :--- | :--- |
| workbench.enable.create.account | Sets whether the login screen includes a link to allow users to create their own BMS accounts | false |
| footer.message | Sets a text message to appear on the login screen | |

**SMTP Settings for Forgot password functionality – (CAREFUL – consult IBP)**

| Configuration Item  | Details | Default Setting |
| :--- | :--- | :--- |
| mail.server.host |  | smtp.mandrillapp.com |
| mail.server.port |  | 587 |
| mail.server.protocol |  | SMTP |
| mail.server.username |  | bms-leafnode-test@outlook.ph |
| mail.server.sender.email |  | bms-leafnode-test@outlook.ph |
| mail.server.password |  | iBJX2hG-VIPYrXEz-Cgm3w |
| reset.expiry.hours |  | 24 |

**SMTP Settings for Ask Support functionality – (SNC)**

| Configuration Item  | Details | Default Setting |
| :--- | :--- | :--- |
| support.mail.server.host |  | ibp.imgx.ca |
| support.mail.server.port |  | 25 |
| support.mail.server.protocol |  | SMTP |
| support.mail.server.username |  | ibp@integratedbreeding.net |
| support.mail.server.sender.email |  | ibp@integratedbreeding.net |
| support.mail.server.password |  | wTrREwbNeHTQ |

## Fieldbook Config
### Purpose
In this file we configure:
* Pedigree Generation
* StockID generation
* Seed Source/Origin String generation

### File
This configuration file is located at:
C:\\BMS4\infrastructure\tomcat\webapps\Fieldbook\classes\fieldbook.properties

### Details
| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| pedigree.profile | | default | cimmyt |
| wheat.generation.level | generation levels are numeric and unlimited | 0| |
| default.generation.level | generation levels are numeric and unlimited | 1 | |
| stockid.rules |  | **(SNC)** IDENTIFIER,NOTATION,SEPARATOR |  |
| germplasm.origin.nurseries.default |  | [NAME]:[PLOTNO] |  |
| germplasm.origin.nurseries.wheat |  | n/a | [LOCATION]\\[SEASON]\\[NAME]\\[PLOTNO] |
| germplasm.origin.nurseries.maize |  | n/a | [LOCATION][SEASON]-[NAME]-[PLOTNO] |
| germplasm.origin.trials.default |  | [NAME]:[LOCATION]:[SEASON]:[PLOTNO] |  |
| germplasm.origin.trials.wheat |  | n/a | [NAME]:[LOCATION]:[SEASON]:[PLOTNO] |
| germplasm.origin.trials.maize |  | n/a | [NAME]:[LOCATION]:[SEASON]:[PLOTNO] |

### Additional Notes on StockID and Seed Source Generation
**StockIDs**
stockid.rules=IDENTIFIER,NOTATION,SEPARATOR

**Seed Source**
Germplasm origin (also interchangeably called seed source or plot code) strings for newly created germplasm e.g. are created when advancing or making crosses based on formats configured in the properties file. Some elements of these formats rely on variables being present in the nursery or trial, as detailed below.

The formats consist of placeholders that will be replaced during the generation of the string, along with literal characters that are inserted into the string as they are shown in the configuration file.

**Example:** the format [LOCATION][SEASON]-[NAME]-[PLOTNO] expands to AF15A-MyNursery-1

Currently, the following placeholders are supported in the origin format string.
* **[NAME]** replaced by the name of the nursery/trial.
* **[LOCATION]** replaced by the value of LOCATION_ABBR (cvterm id = 8189) variable if it is present in nursery/trial settings and has a non empty value. Defaulted to empty string otherwise.
* **[SEASON]** replaced by the value of Crop_season_Code (cvterm id = 8371) variable if it is present in nursery/trial settings and has a non empty value. Defaulted to current year and month in YYYYMM format otherwise.
* **[PLOTNO]** replaced by the value of PLOT_NO (cvterm id = 8200) assigned to the germplasm
* **[SELECTION_NUMBER]** replaced by a dash ("-") + the selection number (ear/plant number) IF advancing method results in selection of multiple plants/ears per plot. Nothing is applied if all plots are selected.

The list of placeholders can be expanded to include other variables with a minimal amount of development.

All other characters in the format string are inserted as is, with the exception of the \ character (backslash). If this is expected to be used as separator in between the placeholder components, two of those characters must be used for a single one to appear in final output.
This is because a single \ character is a special programming construct to mean escaping for Strings in the Java programming language.

**Example:** [LOCATION]\\[PLOTNO] is used when a single backslash character is expected to be generated between location and plot number.

The BMS supports default origin formats for both nurseries and trials, as well as distinct formats for the Wheat and Maize crops for CIMMYT in nurseries and trials.

## Crossing Manager Config
### Purpose
In this file we configure:
* Crossing

### File
This configuration file is located at:
C:\\BMS4\infrastructure\tomcat\webapps\BreedingManager\classes\crossing.properties

### Details
| Configuration Item  | Details | Default Setting | CIMMYT Settings |
| :---                | :---    | :---            | :---            |
| pedigree.profile |  | Default | cimmyt |
| wheat.generation.level | generation levels are numeric and unlimited | 0 |  |
| default.generation.level | generation levels are numeric and unlimited | 1 |  |
| stockid.rules |  | **(SNC)** IDENTIFIER,NOTATION,SEPARATOR |  |