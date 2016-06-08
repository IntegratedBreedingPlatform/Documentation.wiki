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

For additional reading see [Controlled Vocabulary Model documentation on Chado Wiki](http://gmod.org/wiki/Chado_CV_Module) which this schema was adopted from.

### Study Data Management System (DMS)
![DMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/StudyDataManagementSystem.png)

For additional reading see [Natural diversity Module documentation on Chado Wiki](http://gmod.org/wiki/Chado_Natural_Diversity_Module) which this schema was adopted from.

Also refer the word document [Phenotyping Data Management System for IBDB-20150430.docx](https://github.com/IntegratedBreedingPlatform/Documentation/raw/master/db_docs/Phenotyping%20Data%20Management%20System%20for%20IBDB-20150430.docx) for the conceptual understanding of the phenotyping related design concepts.

### Genealogy Management System (GMS)
![GMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GeneologyManagementSystem.png)

Read along with
* [2a Genealogy Management System - Overview.pdf](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/2a%20Genealogy%20Management%20System%20-%20Overview.pdf)
* [2b Genealogy Management System - Schema 6-0.pdf](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/2b%20Genealogy%20Management%20System%20-%20Schema%206-0.pdf)
* [3a List Management Module - Overview and Schema ](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/3a%20List%20Management%20Module%20-%20Overview%20and%20Schema%205-5.pdf)
* [3b List Management Module - List Names - Schema 5-6.pdf](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/3b%20List%20Management%20Module%20-%20List%20Names%20-%20Schema%205-6.pdf)

### Inventory Management System (IMS)
![IMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/InventoryManagementSystem.png)

Read along with
* [4 Inventory Management System - Schema 5-4.pdf](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/db_docs/4%20Inventory%20Management%20System%20-%20Schema%205-4.pdf)

## Genotypic Data Management System (GDMS)
![GDMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GenotypingDataManagementSystem.png)

## Data Dictionary and Related Documents

* [Data dictionary for GMS Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-GMS-Schema)
* [Data dictionary for Study Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Study-Schema)
* [Data dictionary for Ontology Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Ontology-Schema)



//TODO remove the line below once we have all data dictionary pages inline.
Database documents of many kinds - including most importantly the docs containing data dictionary are published as PDF files in this directory [https://github.com/IntegratedBreedingPlatform/Documentation/tree/master/db_docs](https://github.com/IntegratedBreedingPlatform/Documentation/tree/master/db_docs)