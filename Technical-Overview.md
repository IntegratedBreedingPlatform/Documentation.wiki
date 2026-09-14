# Introduction

The Breeding Management System (BMS) is a suite of web applications that help breeders manage the breeding process. It consists of tools that support key areas of the breeding workflow:

* Breeding Program Planning
* Creating Studies
* Designing Field Maps
* Experimental Design
* Label Printing
* Running Trials
* Inventory Management
* Managing Germplasm and Lists
* Statistical Analysis of Trial Data
* Cross-Study Queries
* Generating Genotyping Samples


---

# Tech Stack

The technical stack below outlines the technologies used in BMS and the features they enable.

## Core Platform

BMS makes heavy use of Java and related open-source technologies. This section focuses on the key technologies used in BMS.

**Current core versions:**

| Technology | Version |
|---|---|
| Java | 17 |
| Spring Boot | 2.7.18 |
| MySQL | 5.7 |
| Tomcat | 9 |

* **[Spring Framework](https://spring.io/)** (Spring Boot 2.7.18) — A comprehensive framework that supplies enterprise server features around a backbone of dependency injection. Spring offers many capabilities; BMS currently uses a subset and will likely adopt more over time, including:
  * Dependency Injection
  * Security
  * Mail
  * REST
  * Testing
  * Distributed Transaction Management — [Atomikos](https://www.atomikos.com/Main/WebHome)
* **[Hibernate](http://hibernate.org/)** — A long-standing Object-Relational Mapping (ORM) technology, modeled on the Container Managed Beans of EJB 2.0, but lighter, more flexible, and more powerful. Hibernate integrates closely with the Spring Framework to provide enterprise-level data access management.

## UI

* **[JavaScript / jQuery](https://jquery.com/)** — jQuery is a long-established framework that simplifies how JavaScript accesses and manipulates the DOM (the object-oriented representation of an HTML page's structure).
* **[Thymeleaf](http://www.thymeleaf.org/)** — A Spring Framework technology for HTML templating. Templating renders HTML server-side by embedding data from the database directly into the page before sending it to the browser. This contrasts with client-side rendering, where JS and JSON are sent to the browser and the browser itself assembles the page by executing the JavaScript.
* **[AngularJS](https://angularjs.org/) / [Angular](https://angular.io/)** — A popular MVC framework for JavaScript.

## Database

BMS uses MySQL 5.7 as its data store, with InnoDB as the storage engine. InnoDB provides standard ACID-compliant transaction features along with declarative referential integrity.

## Other Technologies Used

* [Liquibase](http://www.liquibase.org/index.html)
* [Tomcat](http://tomcat.apache.org/) 9 — BMS is packaged as a WAR file and deployed to an external Tomcat 9 instance.
* [Maven](https://maven.apache.org/)
* [Gulp](http://gulpjs.com/)
* [Sass](http://sass-lang.com/)
* [Bootstrap](http://getbootstrap.com/)

## Current Architecture Overview

The BMS uses a [multi layered](https://en.wikipedia.org/wiki/Multilayered_architecture) architecture. Layered architecture is a common architecture pattern that is widely used in Java EE applications. Layered architecture organises components into horizontal layer each performing a specific role. Typically a layered architecture has five layers: 

* **Presentation Layer** - This layer is responsible for all user interface and browser communication logic.
* **Business layer** - This layer is responsible for executing business rules associated with the request. The business layer is 
* **Service Layers** - This layer consists of common services used by the business layer. This layer is optional and is often combined into the business layer depending on the applications complixity.
* **Persistence layer** - This layer is responsible for storing application state. Application state is usually stored in a database.
* **Database layer** - The data store chosen for the application.  

The current BMS architecture is depicted below.

![](https://raw.githubusercontent.com/IntegratedBreedingPlatform/Documentation/master/BMS_architecture.png)

BMS must support multiple crops including custom crops. Currently, there is a database for each crop. This requires the application to dynamically switch databases depending on the crop being used. This leads to transactional and performance overheads that are not ideal. Ideally, we would have a [multi-tenanted](https://en.wikipedia.org/wiki/Multitenancy) single database supporting multiple crops and multiple clients.

## Component Architecture

The module level architecture of the BMS is displayed below. The depiction of Middleware in this diagram is a single module. The truth is that middleware is packaged inside each war file deployed as a duplicated library jar. In the near future, we would like to extract middleware behind an API and deploy into the Web Server only once.

* **Workbench** - Workbench serves as the central hub of the BMS, facilitating Single Sign-On (SSO) for all integrated applications and providing essential user management. As the core engine of the system, it orchestrates the entire breeding cycle by managing germplasm, lists, and critical workflows, including:
   * Creating Studies
   * Design Field maps
   * Experimental Design
   * Label Printing
   * Running Trials
   * Generating genotyping samples
   * Manage Inventory

* **Fieldbook**- The Fieldbook module is deprecated and is currently restricted to importing datasets. This functionality is slated for a complete rewrite in a future update.

* **BMSAPI** - This is the API layer of the application used both for internal and external client connection purposes. The goal is to have every UI component access the BMS via the BMSAPI layer as we continue to move towards an API driven architecture (see reference state)


All of the web applications utilize following two libraries for database access and common utility functions:
* [Middleware](https://github.com/IntegratedBreedingPlatform/Middleware)
* [Commons](https://github.com/IntegratedBreedingPlatform/Commons)

In addition to these core web applications, BMS utilizes some proprietary VSNi tools within the framework of the [IBP-VSNi Public-Private Partnership](https://integratedbreeding.net/1863/our-work/ibp-vsni-ppp). These tools are :

* [Breeding View](http://www.vsni.co.uk/)
* [CycDesigN Experimental Design](https://vsni.co.uk/software/cycdesign/)

The following are libraries, standards and technologies which are used by the BMS:
* [Graphviz](http://www.graphviz.org/) ([d3-graphviz](https://github.com/magjac/d3-graphviz))
* [R](http://www.r-project.org/)
* [Flapjack](http://ics.hutton.ac.uk/flapjack/)
* [BrAPI](https://brapi.org/)
* [OpenCPU](https://www.opencpu.org/)

Some external BrAPPs, which are tools built using BrAPI specifications, have been implemented into the BMS or can be launched from the BMS:
* [BrAPI Fieldmap](https://github.com/solgenomics/brapi-fieldmap)
* [BrAPI Graphical Filtering Tool](https://github.com/solgenomics/BrAPI-Graphical-Filtering)
* [TDxPLOR, the trial data explorer](https://github.com/IntegratedBreedingPlatform/ShinyBrAPPs?tab=readme-ov-file#tdxplor)
* [STABrAPP, single trial mixed model analysis](https://github.com/IntegratedBreedingPlatform/ShinyBrAPPs?tab=readme-ov-file#stabrapp)
* [BrAVISE Decision Support](https://github.com/IntegratedBreedingPlatform/ShinyBrAPPs?tab=readme-ov-file#bravise)
* [Gigwa, genotyping data management system](https://southgreen.fr/content/gigwa)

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