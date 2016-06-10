### Introduction

### migration_identity_map
Used to map the identities of entities between BMS V3 and BMS V4 schemas

### migration_report 
Stores user presentable progress messages regarding the migration of a Program DB Schema in to BMS V4

### migration_status 
Stores success/failure status of the individual migration steps for a program

### persons 
Refer to [Persons table description in ibdbv2 schema for extra information](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/8c2%20Administration%20-%20People%20-%20Schema%205-6.pdf).

### schema_version
Schema version, a timestamp string representation, used by the installer for upgrades. Only ever contains a single record

### standard_preset
Jasper report options for the Fieldbook

### template_setting
Storage house for all settings that we save during screen parameter generation in some parts of the BMS (Crossing Manager)

### users
Please also refer to [users table ibdbv2] (https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/8a%20%20Administration%20-%20Users%20and%20Access%20-%20Overview%20and%20Schema%205-4.pdf).

### users_roles
Table mapping users to the three simple roles recognised by the BMS Spring Secrity framework (ADMIN, BREEDER, TECHNICIAN)

### workbench_crop
Catalogue for the Crop Databases available for this installation

### workbench_dataset
Unused - deprecated for V4, removed for V5

### workbench_ibdb_user_map
Table to map Workbench User Id, Project Id and the Id of the same user in the respective Crop Database Schema
Combination of Workbench User Id and Project Id is unique

### workbench_project
Program storage for the BMS. Each record links to program records in an individual Crop Database Schema. This table is misnamed and needs to be more correctly named 'workbench_program'.

### workbench_project_activity
Stores activity records for the Program

### workbench_project_backup
Stores filepath and backup filename for BMS Backup files

### workbench_project_user_info
Tracks last open date of a Program, per User. Used in a very limited way in the BMS, will be removed for V5.

### workbench_project_user_mysql_account
Unused - deprecated for V4, removed for V5

### workbench_project_user_role
Project member mapping - however role_id is redundant, to be removed for V5

### workbench_project_workflow_step
Unused - deprecated for V4, removed for V5


### workbench_role
Unused - deprecated for V4, removed for V5

### workbench_runtime_data
Tracks last logged in user. Single user focussed, used in a very limited way in the BMS, will be removed for V5.

### workbench_security_question
Unused - deprecated for V4, removed for V5

### workbench_setting
Stores the installation directory for the BMS. Only ever contains one record. Likely to be removed for V5.

### workbench_sidebar_category
Stores the categories appearing in the BMS side menu.

### workbench_sidebar_category_link
Stores links that reside in each category in the side menu for the BMS

## workbench_tool
Tools that operate within the workbench portal application view.

### workbench_tool_config
Allows for name-value pair based configuration for a User Added Tool incorporated to the BMS suite. Screen currently non-operational.

### workbench_tool_input
Unused - deprecated for V4, removed for V5

### workbench_tool_output
Unused - deprecated for V4, removed for V5

### workbench_tool_transform
Unused - deprecated for V4, removed for V5

### workbench_user_info
Tracks user login count and token reset details

### workbench_workflow_step
Unused - deprecated for V4, removed for V5

### workbench_workflow_step_tool
Unused - deprecated for V4, removed for V5

### workbench_workflow_template
Unused - deprecated for V4, removed for V5

### workbench_workflow_template_step
Unused - deprecated for V4, removed for V5









