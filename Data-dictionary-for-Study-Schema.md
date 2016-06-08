### Introduction

DMS intro...

### project Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|project_id  | DB Record ID of a dataset. One study (Nursery/Trial) comprises of three datasets (STUDY, PLOT and ENVIRONMENT).|Integer  | 4  |
|name|Name of the dataset.|Text|255|
|description|Description of the dataset|Text|255|
|program_uuid|Unique ID of the program record in workbench_project table in workbench database.|Text|36|

Following example shows the three (dataset) rows in project table that are inserted when a trial (named T1) is created in BMS:

```
+------------+----------------+----------------+--------------------------------------+
| project_id | name           | description    | program_uuid                         |
+------------+----------------+----------------+--------------------------------------+
|      25007 | T1             | T1             | 36ad2439-9e16-47ae-bf72-355be4c1a764 |
|      25008 | T1-ENVIRONMENT | T1-ENVIRONMENT | 36ad2439-9e16-47ae-bf72-355be4c1a764 |
|      25009 | T1-PLOTDATA    | T1-PLOTDATA    | 36ad2439-9e16-47ae-bf72-355be4c1a764 |
+------------+----------------+----------------+--------------------------------------+
```

### projectprop Table

Stores name/value pair style properties for each of the dataset in *project* table.

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|projectprop_id|Primary key. DB record id.|Integer| 4|
|project_id|Foreign key to the project table record of the dataset.|Integer|4|
|type_id|Foreign key to the cvterm table. Represents the "name" part of the name/value property.|Integer|4|
|value|Value of the property|Text|255|
|rank|One property is described in this table with multiple rows. Rank is used to group related properties.|Integer|4|

### project_relationship Table

Defines relationships for the three dataset entries in project table.

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|project_relationship_id|Primary key. DB record id.|Integer|4|
|subject_project_id|Subject part of the relationship.|Integer|4|
|object_project_id|Object part of the relationship.|Integer|4|
|type_id|Foreign key to the cvterm table which defines the type of relationship|Integer|4|

### nd_experiment Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_experiment_id|||
|nd_geolocation_id|||
|type_id|||

### nd_experimentprop Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_experimentprop_id|||
|nd_experiment_id|||
|type_id|||
|value|||
|rank|||

### nd_experiment_project Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_experiment_project_id|||
|project_id|||
|nd_experiment_id|||

### nd_experiment_phenotype Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_experiment_phenotype_id|||
|nd_experiment_id|||
|phenotype_id|||

### phenotype Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|phenotype_id|||
|uniquename|||
|name|||
|observable_id|||
|attr_id|||
|value|||
|cvalue_id|||
|assay_id|||

### phenotype_outlier Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|phenotype_outlier_id|||
|phenotype_id|||
|value|||
|date_modified|||

### nd_experiment_stock Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_experiment_stock_id|||
|nd_experiment_id|||
|stock_id|||
|type_id|||

### stock table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|stock_id|||
|dbxref_id|||
|organism_id|||
|name|||
|uniquename|||
|value|||
|description|||
|type_id|||
|is_obsolete|||

### nd_geolocation Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_geolocation_id|||
|description|||
|latitude|||
|longitude|||
|geodetic_datum|||
|altitude|||

### nd_geolocation_prop Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|nd_geolocationprop_id|||
|nd_geolocation_id|||
|type_id|||
|value|||
|rank|||