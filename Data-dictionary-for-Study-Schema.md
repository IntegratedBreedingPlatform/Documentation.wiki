### Introduction

DMS intro...

### project Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|project_id  | DB Record ID of a dataset. One study (Nursery/Trial) comprises of three datasets (STUDY, PLOT and ENVIRONMENT).|Integer  | 4  |
|name|||
|description|||
|program_uuid|||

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

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|projectprop_id|||
|project_id|||
|type_id|||
|value|||
|rank|||

### project_relationship Table

| Column Name | Description | Type | Size (bytes) |
| ------------- | ------------- | ------------- | ------------- |
|project_relationship_id|||
|subject_project_id|||
|object_project_id|||
|type_id|||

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