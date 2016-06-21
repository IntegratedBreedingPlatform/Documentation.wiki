# Create Trial
![Open Trial Sequence Diagram](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3JlYXRlIFRyaWFsIFdvcmtmbG93CgpVc2VySW50ZXJmYWNlLT4rACEGACEFQ29udHJvbGxlcjoAMQ0Kbm90ZSByaWdodCBvZgBSBwAhEUluaXQgc2Vzc2lvbiBvYmplY3QgXG4gVXNlclNlbGVjdGlvbgoAWRUtLT4tAIEKDTogRGlzcGxheSBJbnB1dCBTY3JlZW4AgSoSSW1wb3J0R2VybXBsYXNtTGlzdACBOAwAcQYgABcJIExpc3QAgT4PACMgdG9yZSBpbgCBOCEAbh0AgUYbAIIVBmVkAIEWBgCDDRFNYW5hZ2VTZXR0aW5ncwCDFQxBZGQgRW52aXJvbm1lbnQgVmFyaWFibGUgKG4gdGltZXMpAIMoDwAxGgCBPCkAdhgAgyYbYWRkZWQgdgCBFgcAgS8yAIFXCUNvbmRpdGlvbgCBWQgAWoEGZQCCeAtjAIEaCQCBcQUAgx4wVHJhaXRzAIIrgRUAgRUGAIgrEkV4cERlc2lnbgCILwxHZW5lcmF0ZSBFeHBlcmltZW50YWwgACIGAIg8DwArFQCGSykAaxMAiDAbbWVhc3VyZQCGKAV0AIR3FgCJdRdTdWJtaXQgY29sAIclB3QAik8FaW5mb3JtYQCJUwUAiX0lAIgkKQCJfihTdWNjZXNzIHNpZ25hbACJbzFGaW5hbCBTYXZlAIkgHz4rRGF0YWJhc2VQZXJzaXN0ZW5jZVNlcnZpY2VzOiAADgcKAAobLT4tAIsOHwBTB2FuY2UgcwCBUgZmdWwAeSAAgXMfAI1eD09wZW4AjVkRUmVkaXJlY3QgdG8gb3BlbiB0aGUgYwCOOAUAg2MHCg&s=roundgreen)

## Query Stats

Core query stats for creating 200 Locations, with each environment having 1 environment property LOCATION_ABBR one environment condition SITE_SOIL_PH, 50 Germplasm entries, 3 replication, 25 Traits. No measurements.

* Number of selects : 215,720  (214,026 of them are: select @@session.tx_read_only. Eliminated by adding useLocalSessionState=true in MySQL driver connection properties). So 1694 selects from BMS. 722 prepare select statements, 1448 execute selects.
* Number of inserts : 151,934 (includes prepare statements)


Key steps of database interaction:

1) Create trial environment/instance/location (nd_geolocation/nd_geolocationprop) records. 4 inserts per environment as below. **Total 800 inserts**.

	insert into nd_geolocation (altitude, description, geodetic_datum, latitude, longitude) values (NULL, '1', NULL, NULL, NULL)

	insert into nd_geolocationprop (nd_geolocation_id, rank, type_id, value) values (1, 2, 8189, 'Loc1')  <-- 8189 = LOCATION_ABBR
	insert into nd_geolocationprop (nd_geolocation_id, rank, type_id, value) values (1, 3, 8135, '10110') <-- 8135 = EXPT_DESIGN
	insert into nd_geolocationprop (nd_geolocation_id, rank, type_id, value) values (1, 4, 8131, '3')     <-- 8131 = NREP

2) Create Basic trial information (project/projectprop) records.

	  3 inserts into project (3 datasets)
	161 inserts into projectprops (We only have one extra attribute STUDY_INSTITUTE = CIMMYT in settings tab)

	3 inserts (cvterm id, name, definition definintion) for property name and 1 insert for property value, e.g. study name is stored with:

		insert into projectprop (project_id, rank, type_id, value) values (25007, 2, 1805, 'STUDY_NAME')					<-- 1805 = Study Detail
		insert into projectprop (project_id, rank, type_id, value) values (25007, 2, 1060, 'Study - assigned (DBCV)')		<-- 1060 = Variable description
		insert into projectprop (project_id, rank, type_id, value) values (25007, 2, 1070, '8005')							<-- 1070 = Standardvariableid
		insert into projectprop (project_id, rank, type_id, value) values (25007, 2, 8005, 'Mega Trial 764')				<-- 8005 = STUDY_NAME

3) Create observation unit/plots (nd_experiment and phenotype) records. **MAJOR HOTSPOT**

	200 inserts for the SITE_SOIL_PH value for each environment condition
		insert into phenotype (assay_id, attr_id, cvalue_id, name, observable_id, uniquename, value, phenotype_id) values (NULL, NULL, NULL, '8270', 8270, NULL, '6', 500)  <-- 8270 = SITE_SOIL_PH

	200 inserts for join table for the SITE_SOIL_PH value for each environment condition
		insert into nd_experiment_phenotype (nd_experiment_id, phenotype_id, nd_experiment_phenotype_id) values (501, 500, 500)

	30000 inserts into nd_experiment
	30000 inserts into nd_experiment_project (join table)
	60000 inserts into nd_experimentprop table (because of two properties per plot PLOT_NO and REP_NO)

		  insert into nd_experimentprop (nd_experiment_id, rank, type_id, value) values (702, 9, 8210, '1')   <-- 8210 = REP_NO
		  insert into nd_experimentprop (nd_experiment_id, rank, type_id, value) values (702, 10, 8200, '2')  <-- 8200 = PLOT_NO

	30000 inserts into nd_experiment_stock (join table)

		insert into nd_experiment_stock (nd_experiment_id, stock_id, type_id) values (701, 1, 1000)  <-- 1000= IBDB structure. Dont know why we do this!
		insert into nd_experiment_stock (nd_experiment_id, stock_id, type_id) values (702, 2, 1000)
		insert into nd_experiment_stock (nd_experiment_id, stock_id, type_id) values (703, 3, 1000)
		...
		insert into nd_experiment_stock (nd_experiment_id, stock_id, type_id) values (30700, 21, 1000)

	50 inserts into stock (50 entries)
	50 inserts into stockprop (50 entries entry type value for each)

		insert into stockprop (rank, stock_id, type_id, value) values (5, 1, 8255, '10170')      <-- 8255 = ENTRY_TYPE, 10170 = Test Entry

4) Save snapshot of germplasm list for trial (ListData_Project - list copy)

	1 insert into  listnms for saving list copy name
			insert into listnms (listdate, listdesc, eDate, listlocn, listref, listname, notes, lhierarchy, program_uuid, projectId, sdate, liststatus, listtype, listuid) values (20160616, 'Test of large germplasm list import', NULL, NULL, 2, '50 maize list test', '', NULL, '36ad2439-9e16-47ae-bf72-355be4c1a764', 25007, NULL, 1, 'TRIAL', 1)

	50 inserts into listdata_project to save list entries like:

		insert into listdata_project (check_type, designation, duplicate_notes, entry_code, entry_id, germplasm_id, group_name, list_id, seed_source) values (10170, 'CML502-123', NULL, '1', 1, 5, 'CML176/CML264', 3, 'AF06A-251-2')

## JAMon Timing markers

![Timing Markers for Create Mega Trial](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/trial_creation_jamon_markers_average_of_12_megatrial_creation.png)


# Open Trial

# Import Export Measurements

![Import Measurements] (https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgSW1wb3J0IE1lYXN1cmVtZW50cwoKAA8GU3R1ZHlDb250cm9sbGVyLT4AAhU6Cm5vdGUgcmlnaHQgb2YASgcALQ8KICAgIGkAZgVGaWxlAAEOZVdpdGhUeXAAEQZ2YWxpZGF0ZQAjBWVuZCAAWgUAPFdzYXYAQiMrRmllbGRCb29rTWlkZGxld2FyZVNlcnZpY2U6AD4FAIIzC1Jvd3MoKQoAGBotPldvcmtib29rU2F2ZXI6c2F2ZQAKCFZhcmlhYmxlcwAVK3JlbW92ZURlbGV0ZWQAOAlBbmRPYnNlcnZhdGlvbgAkLHNhdmVUcmlhbAAJN2NyZWF0ZVN0b2Nrc0lmTmVjZXNzYXJ5AIF1HQCEcgwAggwFAIUCDQCFEAwtPlBoZW5vVHlwZQCCNQpPclVwZGF0ZQCFBAZvdmVyIACCVw0sAIVRDVNhdmVOdXJzZXJ5CmZsb3cgaXMgY292ZXJlZCBpbgpDAIE7BSAAGwcgCldvcmtmbG93AIUDCQoK&s=rose)

The Import Measurements flow shows no significant time spent importing measurements. The bottlenecks occur inside the Save Nursery/Trial section of the product, which is covered in the Create/Open Trial section of this page.

![Export Measurements] (https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgSW1wb3J0IE1lYXN1cmVtZW50cwoKRXhwb3J0U3R1ZHlDb250cm9sbGVyLT4AAhU6ZG8AKQYAHhhGaWVsZGJvb2tNaWRkbGV3YXJlU2VydmljZTpnZXRUcmlhbERhdGFzZQALN09ic2VydmF0aW9ucwCBIhhTZXR0aW5nc1V0aWw6cmVzZXRCcmVlZGluZ01ldGhvZFRvSWQKABkMACQPZwAhEEluZGljZXMKbG9vcAAqD09udG9sb2d5AIFaC1Byb3BlcnR5CmVuZApub3RlIGxlZnQgb2YgAIENDApCZWZvcmUgZml4IC0gMTAgbG9jAIFRBiwgNTAwIGVudHJpZXMsIDI2IHNlYwpBZnRlcgAnB2xlc3MgdGhhbgAlBW1pbGxpcwplbmQgbm90ZQBtBm92ZXIAYw0sAIEbDwpXZSBjYWNoZWQgAIE8CCBSZXN1bHRzIAp0byByZWR1Y2UgREIgdHJhZmZpYywgYnV0IHRoZQpyZWFsIHJlYXNvbnMgZm9yIHN0b3JpbmcgCgCCYAggAIJjBiB0ZXJtcyBpbiB0aGUgCgBfCW5lZWQgcmV2aWV3aW5nIGFuZCAKZWxpbWluYXRpbmcAgUEKCg&s=rose)

The BMS is littered with transformations, suggesting that we have 
* mismatch in the data structures we transpose throughout the application
* semi-generic structures that need filtering and refining
The Breeding Method codes are found in the Methods tables, but the keys that identify these codes are varied and stored in the Ontology. Switching between ids, names and codes for Breeding Method at the plot level is costing us dearly in performance pitfalls in the code.

# Advance

![Advance Nursery Sequence Diagram] (https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQWR2YW5jaW5nIFNlcXVlbmNlCgoACgpDb250cm9sbGVyLT4rTmFtaW5nU2VydmljZTogYQA1BWVOdXJzZXJ5CgARDS0-AB8OCm5vdGUgcmlnaHQgb2YgAD0NCiAgICBnZXQAgQEJU291cgAQByhwbGFudGVkIEdlcm1wbGFzbSkAKAduZXJhdGUADglMaXN0CmVuZCAAZAUAfRArUnVsZXNFbmdpbmU6IHJ1bgALBShuYW1lKQoAEQstPlJ1bGVMaXN0OlJ1bGU6UnVuAB4HAIE7BW92ZXIgABoIClJvb3ROYW1lClNlcGFyYXRvcgpQcmVmaXgKQ291bnQKU3VmZml4ClVuaXF1ZU5hbWUoREIgY2hlY2spAIEhCQB4BUxpc3QAdAYAgRsIbmV3IG5hbQAZBgCBEwkAgnIOABsJAIJNDwCBFgp1biA6IH43MDBtcwAIBXdpdGggAIEJBgCBAgYgOiA4NSBzZWMKUkVHSVNUUlkgUkVRVUlSRUQAgRgKCgoKCgoKCgo&s=rose)

Advancing is hampered **only** by the unique name checking for Germplasm as is required in most systems. These candidate names should first be 'allocated' from a Name Registry that can discern for a batch of records up front as to whether a range of names are unique.

# Germplasm Search

![Germplasm Search Sequence Diagram](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgR2VybXBsYXNtIFNlYXJjaAoKcGFydGljaXBhbnQgVXNlcgAEDQAmCQAoBlJlc3VsdHNDb21wb25lbnQAFhZEYXRhTWFuYWcANRhRdWVyeQBsDVBlZGlncmVlIFNlcnZpY2UAgQkNQ3JvcCBEYXRhYmFzZQoKVXNlci0-KwB8HzogZG8AgV0GKACBZAcgAHIFICkKCgCBNx8AUQwAgUELOiBjb3VudACCMgZGb3IAgkIJAEYKAIFvCy0-KwCBKw06IENvdW50IACCPQYAgQYGCgCBTQ0tLT4tAGIWVG90YWwgTnVtYmVyIG9mIGFwcGxpY2FibGUgUm93cwBqFgBCDACCCxgAOSBub3RlIGxlZnQgb2YAg2wgOiAKNTAgbXMKZW5kIAA0BW92ZXIgAII0OkdldCBQYWdlIE9uZSBvZgCCMggoYXBwbHkAhT8JAIUMBykAgm0YAIRnDjogcwCDLhEAgjULAIUUBQCDKBIAhDMGZACEewcgdXNpbmcgTmFtZSwgSW52ZW50b3J5LCBNR0lEIG1lbWJlcnMAgz8bAIEBBwCBVQUxAIEIByByAIZTBiBmb3JtIHRoZQBkCQCBDBAAhAsZADsVAINgOgA5FgCDYS8zOACDfBRhbHQgRm9yIGVhAIFwCSBnZW5lcmF0ZSBwAIgBCHN0cmluZwCHCCMAiCsQOiBHADYXIGZvciBldmVyeQBvCGZvdW5kAIEMBVJlY3Vyc2l2ZSBUcmVlIEZldGNoaW5nIAoAiQoQAIdGElRyYXZlcnNlIGcAilMJdHJlZSB0bwCBPRoAh2gRAIE0EgAjNGVuZACBHxIAh2UkAIIrCGQAin8LAEkKAIdYLzEsODUzAId3EwCKVyAtPi1VcwCFQQtvZgCLMggAjHEHCgoK&s=roundgreen)

## Key Stats
* Total Germplasm Search took **2513 ms**
* Count Query took - **50 ms**
* Search for germplasm took - **38 ms**
* Pedigree Generation Took - **1853 ms i.e. 73% percent of the total processing time.**

## Recommendation 
1. Optimise Pedigree String retrieval be storing the pedigree string
    - Lazy generation of pedigree string.
    - Batch processor to update pedigree string when Pedigree string is invalidated.
2. Possible database optimisations by moving the selection history out of the germplasm table.
3. Alternative approaches to storing ancestry tree
