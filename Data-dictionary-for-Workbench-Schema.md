## Introduction

Database of the Workbench (portal) application. Key modules are: programs, user, menu system, migration and related configuration.

## User Management

### persons 
Refer to [Persons table description in ibdbv2 schema for extra information](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/8c2%20Administration%20-%20People%20-%20Schema%205-6.pdf).

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| personid | Unique Identifier for a person and the Primary Key for the table | INT | 11 | YES |
| fname | First Name | VARCHAR | 20 | YES |
| lname | Last Name | VARCHAR | 50 | YES |
| ioname | Initials Or Other Names | VARCHAR | 15 | NO |
| institid | Foreign Key to institut.id | INT | 11 | NO |
| ptitle | Title of the Person | VARCHAR | 25 | NO |
| poname | Person's name in another language | VARCHAR | 50 | NO |
| plangu | Language of the other name - links to the udflds table | INT | 11 | NO |
| pphone | Person's phone number in text | VARCHAR | 20 | NO |
| pextent | Person's extension number | VARCHAR | 20 | NO |
| pfax | Person's FAX number | VARCHAR | 20 | NO |
| pemail | Person's email address | VARCHAR | 40 | YES |
| prole | Person's role (coded) | INT | 11 | NO |
| sperson | Person's start date | INT | 11 | NO |
| eperson | Person's date of departure | INT | 11 | NO |
| pstatus | Person's status - links to udflds | INT | 11 | NO |
| pnotes | Notes | VARCHAR | 255 | NO |
| contact | Contact information for the Person | VARCHAR | 255 | NO |

### users
Please also refer to [users table ibdbv2] (https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/8a%20%20Administration%20-%20Users%20and%20Access%20-%20Overview%20and%20Schema%205-4.pdf).

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| adate | Date of creation of the record YYYYMMDD | INT | 11 | YES |
| cdate | Date the userID was closed YYYYMMDD | INT | 11 | NO |
| instalid | Number of the ICIS installation to which the user belongs. Zero if the user has access to all local dbs| INT | 11 | NO |
| personid | Foreign Key to the persons .id column - 1:1 mapping | INT | 11 | YES |
| uaccess | User Access (coded, please see original docs) | INT | 11 | NO |
| uname | username : used to login | VARCHAR | 30 | YES |
| upswd | password : BCrypt encrypted | VARCHAR | 60 | YES |
| userid | Primary Key and Unique identifier | INT | 11 | YES |
| ustatus | User Status - Unassigned = 0 | INT | 11 | NO |
| utype | User Type (coded, please see original docs) | INT | 11 | NO |

### users_roles
Table mapping users to the three simple roles recognised by the BMS Spring Secrity framework (ADMIN, BREEDER, TECHNICIAN)

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| id | Primary Key : internal use only | INT | 11 |
| userid | foreign key to users.id to represent a user in the system | INT | 11 |
| role | a String representation of the role, choose from 'ADMIN', 'TECHNICIAN', 'BREEDER' | VARCHAR | 30 |


## Configuration

### schema_version
Schema version, a timestamp string representation, used by the installer for upgrades. Only ever contains a single record

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| version |  A string representation of a date that represents the date at which the schema was stable. Currently set to '20150131' which is the date at which the local schemas were merged.| VARCHAR | 32 |
 
### standard_preset
Jasper report options for the Fieldbook

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| standard_preset_id | primary key for the table - only used internally | INT | 11 |
| tool_id | The primary key for the workbench_tool record describing the BMS Application (Fieldbook, Crossing Manager, Study Browser etc.) that is configured with these presets (currently Fieldbook is the only application that is set) | INT | 10 |
| tool_section | A string representation of the constant in the code referred to to access the report e.g. FB_LBL_PRINT_CUSTOM_REPORT | VARCHAR | 255 |
| crop_name | A string representation of the crop stored in workbench_crop table | VARCHAR | 255 |
| name | A screen printable name for the report | VARCHAR | 255 |
| configuration | XML text that captures the report parameters | TEXT |

### template_setting
Storage house for all settings that we save during screen parameter generation in some parts of the BMS (Crossing Manager)

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| template_setting_id | Primary Key : internal use only | INT | 10 |
| project_id | Link to primary key of the project table - project.id - which represents the Program | INT | 11 |
| tool_id | Link to workbench_tool.id : the tool for which settings are being saved | INT | 10 |
| name | The user specified name under which to serve and then reload the settings | VARCHAR | 75 |
| configuration | XML representation of the settings | TEXT |
| is_default | boolean option to select as default for this tool (0=false, 1=true) | TINYINT | 1 |

### workbench_crop
Catalogue for the Crop Databases available for this installation

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| crop_name | Free text describing a crop - these names appear in the Create Program Crop Selection dropdown| VARCHAR |32|
| db_name | Database schema name storing the crop data | VARCHAR | 64 |
| schema_version | Same as the BMS product version | VARCHAR | 32 |
| plot_code_prefix|Contains prefix string that will be used for custom observation unit IDs|VARCHAR|4|
| use_uuid|Indicates if program studies should use UUID or custom observatiion unit IDs|tinyint|1|

## Breeding Program

### workbench_project
Program storage for the BMS. Each record links to program records in an individual Crop Database Schema. This table is misnamed and needs to be more correctly named 'workbench_program'.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| project_id | Primary Key : internal use only | INT | 10 |
| user_id | Foreign Key to the user.id table to denote creator and owner of the Program | INT | 10 |
| project_name | Name of the program, will appear on the dashboard | VARCHAR | 255 |
| start_date | The creation date of the program | DATE |
| project_uuid | The unique Business Key used to identify the Program in the crop database. This key is found in  ibdbv2_crop_merged.project.program_uuid ibdbv2_crop_merged.listnms.program_uuid| VARCHAR | 36 |
| crop_type | the string representation of the crop, as outlined in workbench_crop.crop_name | VARCHAR | 32 |
| last_open_date |  the last date that this program was opened by anyone (used for program activity)| TIMESTAMP | |

### workbench_project_user_info
Tracks last open date of a Program, per User. Used in a very limited way in the BMS, will be removed for V5.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| last_open_date | last time the program was opened (this is a duplicate of the workbench_project data) | TIMESTAMP |
| project_id | Foreign Key to the workbench_project.id table.column (stores Programs) | INT | 10 |
| user_id | Foriegn Key to the workbench user.id column | INT | 11 |
| user_info_id | Primary Key : internal use only | INT | 10 |

### workbench_user_info
Tracks user login count and token reset details

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| user_id | Primary Key : internal use only | INT | 11 |
| login_count | Number of times unsuccessfully logged in | INT | 11 |
| reset_token | Token recorded to denote permission to change the password | VARCHAR | 255 |
| reset_expiry_date | Datetime at which he alarm switches off. | DATETIME |

### workbench_ibdb_user_map
Table to map Workbench User Id, Project Id and the Id of the same user in the respective Crop Database Schema
Combination of Workbench User Id and Project Id is unique


| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| ibdb_user_id | The Primary Key id of the user record in the crop_db.users table (e.g. if the Program described by project_id is maize, then this id will point to the user in ibdbv2_maize_merged) | INT | 11 |
| ibdb_user_map_id | Primary Key : internal use only | INT | 10 |
| project_id | A Foreign Key to the Primary Key of the workbench_project table (should really be named 'Program_id') | INT | 10 |
| workbench_user_id | a Foreign Key to the user.is column to represent the user | INT | 11 |

### workbench_project_activity
Stores activity records for the Program

### workbench_project_backup
Stores filepath and backup filename for BMS Backup files

### workbench_project_user_role
Project member mapping - however role_id is redundant, to be removed for V5

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| project_user_id | Primary Key : internal use only | INT | 10 |
| project_id | Program id (FK to Primiary Key workbench_project table) | INT | 10 |
| user_id | key to the workbench user. id column | INT | 11 |
| role_id | the Role used for the now redundant Workflow Templates for Conventional and MAB workflows, etc) | INT | 10 |


### workbench_runtime_data
Tracks last logged in user. Single user focussed, used in a very limited way in the BMS, will be removed for V5.

### workbench_setting
Stores the installation directory for the BMS. Only ever contains one record. Likely to be removed for V5.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| installation_directory | String based representation of the installation directory - currently defaulted by the installer to C:\BMS4\ | VARCHAR | 255 |
| setting_id | Primary Key : internal use only | INT | 10 |

## Menu System

### workbench_sidebar_category
Stores the categories appearing in the BMS side menu.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| sidebar_category_id | Primary Key : internal use only | INT | 11 |
| sidebar_category_label | A Sentence Case representation of the label that appears on the screen. Currently transformed to all capitals in the menu bar | VARCHAR | 255 |
| sidebar_category_name | Internal string based key to represent the menu-group item | VARCHAR | 255 |

### workbench_sidebar_category_link
Stores links that reside in each category in the side menu for the BMS

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| sidebar_category_link_id | Primary Key : internal use only | INT | 11 |
| tool_name | string based key to represent the tool displayed in the menu-group | VARCHAR | 128 |
| sidebar_category_id | FK to the Workbench_sidebar_category.id record, grouping this record under that major menu heading | INT | 11 |
| sidebar_link_name | A string based key for the name | VARCHAR | 255 |
| sidebar_link_title | String based term to be displayed on screen | VARCHAR | 255 |

## workbench_tool
Tools that operate within the workbench portal application view.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| tool_id | Primary Key : internal use only | INT | 10 |
| name | String based key representation of the tool | VARCHAR | 128 |
| group_name | string_underscore fomatted key for identification of this record | VARCHAR | 128 |
| title | Sentence case based representation that appears in the menu | VARCHAR | 255 |
| version | Maven based build/release version | VARCHAR | 16 |
| tool_type | Describes the type of technology the tool is built in | ENUM('WEB','WEB_WITH_LOGIN','NATIVE','WORKBENCH','ADMIN') |
| path | URL to the tool for opening | TEXT |
| parameter | parameters for the tool - currently unused by presents | VARCHAR | 255 |
| user_tool | Unsure, all set to zero at present | TINYINT | 1 |

### workbench_tool_config
Allows for name-value pair based configuration for a User Added Tool incorporated to the BMS suite. Screen currently non-operational.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| config_id | Primary Key : internal use only> | INT | 10 |
| tool_id | Foreign Key to workbench_user.tool.id | INT | 10 |
| config_key | configuration parameter : name | VARCHAR | 255 |
| config_value | Cconfiguration parameter : value | VARCHAR | 255 |


## v3 to v4 Migration

### migration_identity_map
Used by the Migrator tool to map the identities of entities between BMS V3 and BMS V4 schemas.

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| id | |INT | 11 |
| crop_name | |VARCHAR | 200 |
| program_name | |VARCHAR | 200 |
| entity_name | |VARCHAR | 200 |
| dual_database_id | |INT | 11 |
| merged_database_id | |INT | 11 |


### migration_report 
Stores user presentable progress messages regarding the migration of a Program DB Schema in to BMS V4

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| reportKey | | VARCHAR | 45 |
| sectionKey | | VARCHAR | 45 |
| messageNumber | | INT | 11 |
| message | | VARCHAR | 512 |

### migration_status 
Stores success/failure status of the individual migration steps for a program

| Column Name | Description | Type | Length (bytes) |
| --- | --- | --- | --- |
| componentKey || VARCHAR | 45 |
| stageKey | |VARCHAR | 45 |
| status | | VARCHAR | 45 |


## Deprecated Tables

### workbench_workflow_step
Unused - deprecated for V4, removed for V5

### workbench_workflow_step_tool
Unused - deprecated for V4, removed for V5

### workbench_workflow_template
Unused - deprecated for V4, removed for V5

### workbench_workflow_template_step
Unused - deprecated for V4, removed for V5

### workbench_project_workflow_step
Unused - deprecated for V4, removed for V5

### workbench_project_user_mysql_account
Unused - deprecated for V4, removed for V5

### workbench_role
Unused - deprecated for V4, removed for V5

### workbench_dataset
Unused - deprecated for V4, removed for V5

### workbench_security_question
Unused - deprecated for V4, removed for V5

### workbench_tool_input
Unused - deprecated for V4, removed for V5

### workbench_tool_output
Unused - deprecated for V4, removed for V5

### workbench_tool_transform
Unused - deprecated for V4, removed for V5