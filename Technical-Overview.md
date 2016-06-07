# Introduction

Breeding Management System (BMS) is a suite of web applications and desktop tools that help breeders manage the breeding process. It consists of tools that help in following key areas of the breeding process:

* Breeding Program Planning
* Creating Nurseries
* Design Field maps
* Experimental Design
* Label Printing
* Running Trials
* Seed Inventory Management
* Managing Germplasm and Lists
* Statistical Analysis of Trial Data
* Cross Study Queries
* Genotyping Dataset Management

# History

There are a couple of key things to keep in mind when looking at the current BMS architecture. 

## BMS Desktop Application

The BMS was originally conceptualised as a desktop application essentially for developing nations i.e. Sub-Saharan Africa and south and south-east Asia. The primary purpose BMS was to provide a set of interconnected tools to help **individual breeders** manage their day to day activity.

## BMS Enterprise Application

Around 18 months ago there was a major pivot in BMS’s vision. BMS was now envisioned as an enterprise application. The main goal of the BMS was to provide key institutions the same level of technological advancements as leading North American agricultural companies. Potential customers included major CGIAR institutions and GOBI. The move to an enterprise application involved:
* **Database Consolidation** - Originally the BMS was backed by a set of databases for each crop. This was inspired by the ICIS Workbook i.e. a simple excel workbook for individual breeders. The first step toward a multi-user system was consolidating existing databases to enable the addition of application transaction. 
* **Adding application transaction and concurrency controls** 
* **Adding authentication and Authorisation**
* **Plethora of new features**
* **Performance improvements where required** - Since the BMS was originally coded for individual breeders moving to a multi-user system through up a number of performance bottlenecks that need to be analysed and repaired. 

# Tech Stack
[mkdnlink]: https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Technical-Stack

## Component Architecture ##

The module level architecture of the BMS is displayed below. The depiction of Middleware in this diagram is a single module. The truth is that middleware is packaged inside each war file deployed as a duplicated library jar. In the near future we would like to extract middle ware behind an API and deploy into the Web Server only once.

![Modular Overview BMS](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/GCP_Arch_Platform_V4.png)

# Component Applications of BMS

* [Workbench](https://github.com/IntegratedBreedingPlatform/Workbench)
 * Breeding Program Planning
* [Fieldbook](https://github.com/IntegratedBreedingPlatform/Fieldbook)
 * Creating Nurseries
 * Design Field maps
 * Experimental Design
 * Label Printing
 * Running Trials
* [Breeding Manager](https://github.com/IntegratedBreedingPlatform/BreedingManager)
 * Seed Inventory Management
 * Managing Germplasm and Lists
* [Germplasm Study Browser](https://github.com/IntegratedBreedingPlatform/GermplasmStudyBrowser)
 * Cross Study Queries
* [WebService](https://github.com/IntegratedBreedingPlatform/WebService)
* [BMSAPI](https://github.com/IntegratedBreedingPlatform/BMSAPI)
* [Dataset Importer](https://github.com/IntegratedBreedingPlatform/DatasetImporter)
 * Importing Trial and Nursery data in BMS Fieldbook format
* [GDMS](https://github.com/IntegratedBreedingPlatform/GDMS)
 * Genotyping 

All of the web applications utilise following two libraries for database access and common utility functions:
* [Middleware](https://github.com/IntegratedBreedingPlatform/Middleware)
* [Commons](https://github.com/IntegratedBreedingPlatform/Commons)

In addition to these core web applications, BMS utilises some third-party desktop tools for some parts of the overall breeding management workflow. These tools are :

* [Breeding View](http://www.vsni.co.uk/)
 * Experimental Design
 * Single Site Analysis (SSA)
 * Multi Site Analysis (MSA)
* [Breeding Manager](http://www.vsni.co.uk/) - 32-bit only
* [OptiMAS](http://moulon.inra.fr/optimas/index.html)
* [MBDT](https://www.integratedbreeding.net/179/training/bms-user-manual/marker-assisted-backcross-breeding-tool) - 32-bit only.

And following other libraries which are dependencies of the above tools:
* [Graphviz](http://www.graphviz.org/)
* [R](http://www.r-project.org/)
* [Flapjack](http://ics.hutton.ac.uk/flapjack/)
