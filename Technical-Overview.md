# Introduction

Breeding Management System (BMS) is a suite of web applications and desktop tools that help breeders manage the breeding process. It consists of tools that help in key areas of the breeding process:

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

The BMS was originally conceptualised as a desktop application essentially for developing nations i.e. Sub-Saharan Africa, south and south-east Asia. The primary purpose BMS was to provide a set of interconnected tools to help **individual breeders** manage their day to day activity.

## BMS Enterprise Application

Around 18 months ago there was a major pivot in BMS’s vision. BMS was now envisioned as an enterprise application. The main goal of the BMS was to provide key breeding institutions with the same level of technological advancements as leading North American agricultural companies. Potential customers included major CGIAR institutions and GOBII. The move to an enterprise application involved:
* **Database Consolidation** - Originally the BMS was backed by a set of databases (local and central) per program for each crop. This was inspired by the ICIS Workbook i.e. a simple excel workbook for individual breeders. The first step toward a multi-user system was consolidating existing databases to enable the addition of application transaction. 
* **Adding application transaction and concurrency controls** 
* **Adding authentication and Authorisation**
* **Plethora of new features**
* **Performance improvements where required** - Since the BMS was originally coded for individual breeders moving to a multi-user system through up a number of performance bottlenecks that need to be analysed and repaired. 
* **BMSAPI**

# Tech Stack

The Technical Stack, and the corresponding features that are expressed in these different technologies are shown below. The technologies used in the BMS are listed and explained in the order that they were adopted - to explain the technologies, but also to give a historical view of how the application has evolved.

![Tech Stack by War - functionality correlated](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/wars_tech_func.png)


## Primary Platform
The BMS makes heavy use Java and related open source technologies. This section focuses on key technolongies used in the BMS.
 
* [Spring Framework](https://spring.io/) : The Spring Framework is a comprehensive framework that supplies enterprise server features around a backbone of dependency injection. The extra features Spring offers are numerous - we use a subset and will likely adopt more
  * Dependency Injection
  * Security
  * Mail
  * REST
  * Testing
  * Distributed Transaction Management - [Atomikos](https://www.atomikos.com/Main/WebHome)
* [Hibernate](http://hibernate.org/) : Hibernate is a long standing Object-Relational Mapping technology modelled on the Container Managed Beans on EJB 2.0, but lighter, more flexible and more powerful. Hibernate readily couples with the Spring Framework to provide data access management at an enterprise level.

## UI
* [Vaadin 6](https://vaadin.com/home)
 * Vaadin is a GWT derivative. Vaadin takes Java swing style Java and interprets it to JS HTML. The generated HTML is heavily nested and the layout managers can produce generated HTML that is difficult to read and control from the Java alone.
* [Javascript/JQuery](https://jquery.com/)
 * JQuery is a long established framework for making it easy for Javascript code to access and manipulate the DOM - the Object Oriented expression of the underlying structure of the HTML page.
* [Thymeleaf](http://www.thymeleaf.org/)
 * Thymeleaf is a Spring Framework technology for HTML templating. HTML templating is a server side rendering of HTML, that nests data from the DB into the HTML page before sending HTML to the browser. (In contrast, client side rendering occurs when JS and JSON is sent to the browser, and the browser assembles the page by running the Javascript in the browser to create the HTML
* [AngularJS](https://angularjs.org/)
 * AngularJS is a popular MVC framework for Javascript

### Database

BMS uses MySQL as its data store. BMS uses InnoDB as its MySQL storage engine. InnoDB is used to provides the standard ACID-compliant transaction features, along with declarative referential integrity.

## Other Technologies Used
* [Liquibase](http://www.liquibase.org/index.html)
* [Tomcat](http://tomcat.apache.org/)
* [Maven](https://maven.apache.org/)
* [Gulp](http://gulpjs.com/)
* [Sass](http://sass-lang.com/)
* [Bootstrap](http://getbootstrap.com/)
* [Install4j](https://www.ej-technologies.com/products/install4j/overview.html)

# Architecture
According to Martin Fowler, software architecture is the important stuff—whatever that is; this refers to the fact that software architects should concern themselves with those decisions that have high impact on the system and its stakeholders. 

He also believes that “Software architecture is a shared understanding of the system design. This understanding includes how the system is divided into components and how the components interact through interfaces. These components are usually composed of smaller components, but the architecture only includes the components and interfaces that are understood by all the developers.”.

## Current Architecture Overview

The BMS uses a [multi layered](https://en.wikipedia.org/wiki/Multilayered_architecture) architecture. Layered architecture is a common architecture pattern that is widely used in Java EE applications. Layered architecture organises components into horizontal layer each performing a specific role. Typically a layered architecture has five layers: 

* **Presentation Layer** - This layer is responsible for all user interface and browser communication logic.
* **Business layer** - This layer is responsible for executing business rules associated with the request. The business layer is 
* **Service Layers** - This layer consists of common services used by the business layer. This layer is optional and is often combined into the business layer depending on the applications complixity.
* **Persistence layer** - This layer is responsible for storing application state. Application state is usually stored in a database.
* **Database layer** - The data store chosen for the application.  

The current BMS architecture is depicted below. 

![Current Architecture Overview](http://www.gliffy.com/go/publish/image/10693383/L.png)

Note in a number of our legacy application especially those using Vaadin the presentation and business layer have been combined into a single component. This is far from ideal and makes automated testing difficult. 

The architecture used in the Ontology Manager is our desired architecture throughout the system. The Ontology Manager uses AngularJS in the presentation layer. AngularJS enables modularisation of UI components. The BMSAPI component contains both our business and service layer. The BMSAPI interacts with middleware which is our persistence layer which further interacts with MySQL i.e. our database layer.

BMS must support multiple crops including custom crops. Currently, there is a database for each crop. This requires the application to dynamically switch databases depending on the crop being used. This leads to transactional and performance overheads that are not ideal. Ideally, we would have a [multi-tenanted](https://en.wikipedia.org/wiki/Multitenancy) single database supporting multiple crops and multiple clients.

## Component Architecture

The module level architecture of the BMS is displayed below. The depiction of Middleware in this diagram is a single module. The truth is that middleware is packaged inside each war file deployed as a duplicated library jar. In the near future, we would like to extract middleware behind an API and deploy into the Web Server only once.

![Modular Overview BMS](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/GCP_Arch_Platform_V4.png)

* [Workbench](https://github.com/IntegratedBreedingPlatform/Workbench) - The main purpose of the workbench component is to enable single sign on to other BMS application. The Workbench also enables rudimentary user management.

* [Fieldbook](https://github.com/IntegratedBreedingPlatform/Fieldbook) - The filedbook is the heart of the BMS and enables management of various workflows during the breeding cycle. This includes: 
 * Creating Nurseries
 * Design Field maps
 * Experimental Design
 * Label Printing
 * Running Trials
* [Breeding Manager](https://github.com/IntegratedBreedingPlatform/BreedingManager) - The breeding manager enables managements of germplasm and inventory. Major submodules include:
 * Seed Inventory Management
 * Managing Germplasm and Lists
* [Germplasm Study Browser](https://github.com/IntegratedBreedingPlatform/GermplasmStudyBrowser) - This submodule provides the ability to cross germplasm and perform cross-study queries. Warning the cross-study queries part of the application is non-performant and needs further optimisation.
* [BMSAPI](https://github.com/IntegratedBreedingPlatform/BMSAPI) - New effort to build a BRAPI compliant API layer for the BMS. The dream is to have every UI component access the BMS via the BMSAPI layer.
* [Dataset Importer](https://github.com/IntegratedBreedingPlatform/DatasetImporter) - Tool to help import studies (Trial and Nursery) into the system. 
* [GDMS](https://github.com/IntegratedBreedingPlatform/GDMS) - Module to help capture genotypic data. 
* [WebService](https://github.com/IntegratedBreedingPlatform/WebService) - Web service that receives and stores analytic data.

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

The following are libraries which are used by the BMS:
* [Graphviz](http://www.graphviz.org/)
* [R](http://www.r-project.org/)
* [Flapjack](http://ics.hutton.ac.uk/flapjack/)

## Key Workflows

See [Key Workflows](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Key-Workflows) page.

## Key Entities

## Key Class Diagrams

Below are a couple of class diagrams that provide a flavour for some key classes:

### Fieldbook

![Key Workbook Related Classes](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/Workbook.jpg) 
<a href="https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/Workbook.jpg" target="_blank">Workbook Diagram Original Size.</a>

### BMSAPI

#### Ontology Related Classes
![Ontology BMSAPI Ontology Classes](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/Ontology.jpg) 
<a href="https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/Ontology.jpg" target="_blank">Ontology Classes Original Size.</a>

#### Study Related Classes
![Ontology BMSAPI Study Classes](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/Study.jpg) 
<a href="https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/Study.jpg" target="_blank">Study Classes Original Size.</a>

# Transaction Management in the BMS
![BMS Transaction Management Overview](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/BMS%20Transactions.jpeg) 
<a href="https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/BMS%20Transactions.jpeg" target="_blank">BMS Transaction Management Overview Original Size.</a>

![High Level Overview of Tx in the BMS](https://www.gliffy.com/go/publish/image/10797521/L.png)
# Database Schema
See [Database-Schema-Documentation](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Database-Schema-Documentation) page.

# Reference State

A reference architecture is a future state that we wish to move the current architecture towards.   

Business and technology are constantly changing. Architecture must accommodate change have the ability to respond to a constantly changing business and technological environment. There are a couple of patterns that we can use to help accommodate change. This include:
* Reduce intercomponent dependencies
* Leverage industry standards technologies (Hibernate, Spring, Tomcat) and protocols (REST and SOAP)
* Use domain specific architecture - Generic architectures are difficult to change. They are too broad and take into account scenarios that are not used. We must limit the scope of our architecture by taking into account the domain and industry trends.

With the above in mind, our current **high-level** reference architecture is depicted below. Note there are no absolutes in software and undoubtedly this architecture will evolve. 
 
![Reference Architecture Overview](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/images/bms_referencestate_tiers.png)

The architecture above is designed to accommodate three main tasks during a breeding cycle. These includes:

* **Data Collection and Curation** - The main goal of this subsystem is to ensure easy data collection and curation. 
* **Breeding Cycle Management** - The main goal of this subsystem is to ensure easy setup and management of various workflows during a breeding cycle
* **Breeding Analytics** - This subsystem is responsible for the most important part of the breeding cycle i.e. making informed decisions based current and historical data collected.

Note a layered architectural pattern will no be enough to support our reference architecture and will need to look towards other architectural patterns to help realise our reference architecture. 