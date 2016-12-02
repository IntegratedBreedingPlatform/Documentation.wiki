NOTE: These instructions were originally posted on the [IBP Confluence site](https://ibplatform.atlassian.net/wiki/pages/viewpage.action?spaceKey=docs&title=4.0+Properties-Based+Configuration+for+the+BMS#id-4.0Properties-BasedConfigurationfortheBMS-AdditionalNotesonStockIDandSeedSourceGeneration) Going forward, we will maintain this document here.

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

