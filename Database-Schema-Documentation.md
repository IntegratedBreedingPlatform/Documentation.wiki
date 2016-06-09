The BMS database, also referred to as IBDBV2, is a hybrid schema composed of the [ICIS - International Crop Information System (ICIS)](http://cropforge.github.io/iciswiki/articles/i/c/i/ICIS_9693.html) database and also the [CHADO natural diversity model](http://gmod.org/wiki/Chado_Natural_Diversity_Module). The following diagram lists out the tables in the current schema categorised for ICIS vs CHADO origin. The relative 'domains' of the database are also highlighted. There are collections of tables that store data relating to a single real world concept that the application manages.

![BMS DB Schema June 2015](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/bms_schema.png)

See expanded image [here](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/bms_schema.png)

Both schemas are designed to store semi-structured data.

### Semi-structured Data ###

Sometimes we would prefer to store data where each 'row' or item in a table has different number of fields.

Sometimes we are trying to avoid empty fields and sometimes we are trying to allow for fields (columns) we haven't anticipated.


This is what semi-structured data is. A 'core' number of columns are always populated, and then there are optional columns. The number of columns is not restricted. The 'props' tables - projectprop, listdataprop, geolocationprop, cvtermprop are CHADO tables built for this purpose. The udflds table (user defined fields) is also designed to facilitate extra columns for all ICIS tables.

NoSQL databases are 'schemaless' or semi-structured by nature. 


### Challenges of the Schema ###

The challenges we face in the BMS schema are :
* column names are unintelligible
* tables are self referential
* tables contain codes that have extra meaning (e.g. -1 means 'deleted')
* props tables may use many inter-related rows to represent a single column
* our Ontology contains an 'aggregate' of concepts. CHADO has never catered for this.


## Schema Diagrams

**NOTE** Right click the image and choose "Open image in new tab" or similar browser option to see full resolution image with zooming etc.

### Full schema diagram
![Full Schema May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/FullSchema.png)

As you can see there are many tables in the full schema so it is hard to visualise in a single diagram. Following sections show diagrams of the core sub-modules of the schema.

### Ontology Management System (OMS)
![OMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/OntologyManagementSystem.png)

[Data dictionary for Ontology Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Ontology-Schema)

### Study Data Management System (DMS)

![DMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/StudyDataManagementSystem.png)

[Data dictionary for Study Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Study-Schema)

### Genealogy Management System (GMS)
![GMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GeneologyManagementSystem.png)

[Data dictionary for Germplasm Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-GMS-Schema)

## Germplasm List Management Module

![List Management Module](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/ListManagement.png)

[Data dictionary for List Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-List-Management-Schema)

* [3a List Management Module - Overview and Schema ](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/3a%20List%20Management%20Module%20-%20Overview%20and%20Schema%205-5.pdf)
* [3b List Management Module - List Names - Schema 5-6.pdf](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/3b%20List%20Management%20Module%20-%20List%20Names%20-%20Schema%205-6.pdf)

### Inventory Management System (IMS)
![IMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/InventoryManagementSystem.png)

[Data dictionary for Inventory Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Inventory-Schema)

## Genotypic Data Management System (GDMS)
![GDMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GenotypingDataManagementSystem.png)