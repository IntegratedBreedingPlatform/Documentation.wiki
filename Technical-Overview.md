# Introduction

Breeding Management System (BMS) is a suite of web applications that help breeders manage the breeding process. It consists of tools that help in key areas of the breeding process:

* Breeding Program Planning
* Creating Studies
* Design Field maps
* Experimental Design
* Label Printing
* Running Trials
* Inventory Management
* Managing Germplasm and Lists
* Statistical Analysis of Trial Data
* Cross Study Queries
* Generate genotyping samples


# Tech Stack

The Technical Stack, and the corresponding features that are expressed in these different technologies are shown below. 

## Core Platform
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
* [Javascript/JQuery](https://jquery.com/)
 * JQuery is a long established framework for making it easy for Javascript code to access and manipulate the DOM - the Object Oriented expression of the underlying structure of the HTML page.
* [Thymeleaf](http://www.thymeleaf.org/)
 * Thymeleaf is a Spring Framework technology for HTML templating. HTML templating is a server side rendering of HTML, that nests data from the DB into the HTML page before sending HTML to the browser. (In contrast, client side rendering occurs when JS and JSON is sent to the browser, and the browser assembles the page by running the Javascript in the browser to create the HTML
* [AngularJS](https://angularjs.org/) / [Angular](https://angular.io/)
 * Angular is a popular MVC framework for Javascript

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
* [OpenCPU](https://github.com/opencpu/opencpu)
* [SurveyHero](https://www.surveyhero.com/)


## Current Architecture Overview

The BMS uses a [multi layered](https://en.wikipedia.org/wiki/Multilayered_architecture) architecture. Layered architecture is a common architecture pattern that is widely used in Java EE applications. Layered architecture organises components into horizontal layer each performing a specific role. Typically a layered architecture has five layers: 

* **Presentation Layer** - This layer is responsible for all user interface and browser communication logic.
* **Business layer** - This layer is responsible for executing business rules associated with the request. The business layer is 
* **Service Layers** - This layer consists of common services used by the business layer. This layer is optional and is often combined into the business layer depending on the applications complixity.
* **Persistence layer** - This layer is responsible for storing application state. Application state is usually stored in a database.
* **Database layer** - The data store chosen for the application.  

The current BMS architecture is depicted below.

![](https://www.lucidchart.com/publicSegments/view/5780d65b-ff70-49e5-ae15-518f111629d5/image.png)

BMS must support multiple crops including custom crops. Currently, there is a database for each crop. This requires the application to dynamically switch databases depending on the crop being used. 

## Component Architecture

The module level architecture of the BMS is displayed below. The depiction of Middleware in this diagram is a single module. The truth is that middleware is packaged inside each war file deployed as a duplicated library jar. In the near future, we would like to extract middleware behind an API and deploy into the Web Server only once.

* **Workbench** - The main purpose of the workbench component is to enable single sign on to other BMS application. The Workbench also enables rudimentary user management. It also enables managements of germplasm and lists

* **Fieldbook**- The fieldbook is the heart of the BMS and enables management of various workflows during the breeding cycle. This includes: 
   * Creating Studies
   * Design Field maps
   * Experimental Design
   * Label Printing
   * Running Trials
   * Importing datasets
   * Generating genotyping samples

* **BMSAPI** - This is the API layer of the application used both for internal and external client connection purposes. The goal is to have every UI component access the BMS via the BMSAPI layer as we continue to move towards an API driven architecture (see reference state)


* **Inventory Manager** - A powerful module to manage inventory. 


All of the web applications utilize following two libraries for database access and common utility functions:
* [Middleware](https://github.com/IntegratedBreedingPlatform/Middleware)
* [Commons](https://github.com/IntegratedBreedingPlatform/Commons)

In addition to these core web applications, BMS utilizes some proprietary VSNi tools within the framework of the [IBP-VSNi Public-Private Partnership] (https://integratedbreeding.net/1863/our-work/ibp-vsni-ppp). These tools are :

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


 
