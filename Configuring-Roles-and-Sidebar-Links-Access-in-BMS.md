This page serves as a guide how to add a new user role and also how to configure sidebar menu access in BMS.

## Adding a New User Role
1. First, you must first run command in MySQL client to use workbench database. This is achieved by running this script: `USE workbench;`
2. You can now proceed to add a record in **ROLE** table. For example, if we wanted to add a new role "**_Trainer_**", this would be the script for it:
`INSERT INTO `workbench`.`role`(`description`)`
`VALUES`
`('Trainer');`
3. That's it! The new role can now be assigned to a new user (or when updating role of existing user) in Site Admin.

_Important Note: For now, we have restricted any new roles from accessing API methods in BMSAPI project but otherwise, the BMS will work fine for all operations for a user with custom role._


## Configuring Sidebar Access for New Role
Unless we insert records in **workbench_sidebar_category_link_role** table for a new role, the user with that role will not see any tool links in the sidebar menu. 

The template script for inserting is:

INSERT INTO `workbench_sidebar_category_link_role` (`sidebar_category_link_id`, `role_id`)
SELECT `sidebar_category_link_id`, role.id
FROM `workbench_sidebar_category_link` link
INNER JOIN role
WHERE link.tool_name NOT IN (**[list of tools to hide from user]**)
AND role.description = '**[New Role]**';

**TIP**: You may run this script to see tool_name values for links you want to exclude:
`select tool_name, sidebar_link_title from workbench_sidebar_category_link;`

So for example, for the new role "_Trainer_", we wanted to exclude from the sidebar the tools "_Tutorial Save and Load_" and "_Manage Program Settings_", then we would have to run this script:

 INSERT INTO `workbench_sidebar_category_link_role` (`sidebar_category_link_id`, `role_id`)
 SELECT `sidebar_category_link_id`, role.id
  FROM `workbench_sidebar_category_link` link
  INNER JOIN role
  WHERE link.tool_name NOT IN ('backup_restore', 'manage_program')
   AND role.description = 'Trainer';




