Following are some queries that will help in getting a picture of data profiles in BMS crop databases.

# Trials and Nurseries Metadata

Query takes a while (minutes) to run on big crop databases but produces a useful result containing metadata (plot count, trial/nursery name/ folder & program it belongs to etc.

```
select count(ndep.nd_experiment_id) as experiment_count, ndep.project_id as datasetId, p.name as datasetName, folderInfo.folder, dataSetInfo.mainStudyId, dataSetInfo.mainStudyName, wbproj.project_name as workbenchProgramName
	from nd_experiment_project  ndep
    left outer join project p on p.project_id = ndep.project_id    

    
    left outer join (
		select p1.project_id as datasetId, p1.name as dataSetName, p1.description, p2.project_id as mainStudyId, p2.name as mainStudyName 
        
			from project_relationship pr
	
			left outer join project p1 on p1.project_id = pr.subject_project_id
			left outer join project p2 on p2.project_id = pr.object_project_id
    
			where pr.type_id = 1150 -- (is a dataset of relationship)
    
    ) 
    as dataSetInfo on dataSetInfo.datasetId = p.project_id
    
	left outer join (
    
		select p1.project_id, p2.name as folder from project_relationship pr
	
			left outer join project p1 on p1.project_id = pr.subject_project_id
			left outer join project p2 on p2.project_id = pr.object_project_id
			where pr.type_id = 1145 -- (the folder relationship)
	) 
	as folderInfo on folderInfo.project_id = dataSetInfo.mainStudyId
    
    left outer join workbench.workbench_project wbproj on wbproj.project_uuid = p.program_uuid
    
    group by ndep.project_id order by experiment_count desc;
```

# Row count of all tables

```
SELECT table_name, table_rows
  FROM INFORMATION_SCHEMA.TABLES
     WHERE TABLE_SCHEMA = "ibdbv2_maize_merged";
``` 

# Size of database

```
SELECT table_schema AS db, 
   ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS size_mb 
   FROM  information_schema.TABLES 
     GROUP BY table_schema;
```


TODO add other stats queries from https://ibplatform.atlassian.net/browse/IBP-738