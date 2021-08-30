_See also: [Database change tracking and upgrades](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Database-change-tracking-and-upgrades)_

The BMS database, also referred to as IBDBV2, is a hybrid schema composed of the [ICIS - International Crop Information System (ICIS)](http://cropforge.github.io/iciswiki/articles/i/c/i/ICIS_9693.html) database and also the [CHADO natural diversity model](http://gmod.org/wiki/Chado_Natural_Diversity_Module). The following diagram lists out the tables in the current schema categorised for ICIS vs CHADO origin. The relative 'domains' of the database are also highlighted. There are collections of tables that store data relating to a single real world concept that the application manages.

![BMS DB Schema June 2015](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/bms_schema.png)

See expanded image [here](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/bms_schema.png)

Both schemas are designed to store semi-structured data.

# Schema Diagrams

**NOTE** Right click the image and choose "Open image in new tab" or similar browser option to see full resolution image with zooming etc.

## Full schema diagram
![Full Schema Jun 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/FullSchema.png)

As you can see there are many tables in the full schema so it is hard to visualise in a single diagram. Following sections show diagrams of the core sub-modules of the schema.

## Ontology Management System (OMS)
![OMS Jun 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/OntologyManagementSystem.png)

[Data dictionary for Ontology Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Ontology-Schema)

## Study Data Management System (DMS)

![DMS Jun 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/StudyDataManagementSystem.png)

[Data dictionary for Study Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Study-Schema)

## Genealogy Management System (GMS)
![GMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GeneologyManagementSystem.png)

[Data dictionary for Germplasm Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-GMS-Schema)

## Germplasm List Management Module

![List Management Module JUn 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GermplasmListManagementSystem.png)

[Data dictionary for List Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-List-Management-Schema)

## Inventory Management System (IMS)
![IMS Jun 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/InventoryManagementSystem.png)

[Data dictionary for Inventory Management Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Inventory-Schema)

## Genotypic Data Management System (GDMS)
![GDMS May 2016](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/GenotypingDataManagementSystem.png)

## Workbench

![Workbench Schema Jun 2018](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/SchemaDiagrams/Diagrams/Workbench.png)

[Data dictionary for Workbench Schema](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Data-dictionary-for-Workbench-Schema)