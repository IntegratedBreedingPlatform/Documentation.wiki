## Brief History

The BMS was born out of an initiative of the CGIAR Generation Challenge Program which recognized the need for updated information management tools to support plant breeding in the public sector. A key driver was the desire to expand support for genetic markers and marker assisted breeding processes. As a starting point, the BMS adopted the schema of the International Crop Information System (ICIS).  This schema had two principal components: a Genealogy Management System (GMS) and the Data Management System (DMS).  The BMS also adopted a key architectural feature of ICIS: the two database model with a ‘local’ and ‘central’ database.  These two databases had identical schemas but the ‘central’ db was write only and contained historical data.  The ‘local’ db was read-write and housed all of the local program data. This allowed for periodic ‘synchronization’ of multi-site breeding programs for which the sites did not have internet connections. Synchronization was accomplished via the ‘sneaker net’ wherein a data manager would copy local data onto a storage device and physically transport it to the other sites and update each central db with local data from the other installations.

The ability to have local installations on the desktop remained a key requirement of the BMS when the project was initiated. At the same time, there was a strong interest in designing the system in a way that would support future deployment as a web application.  To bridge these very different deployment scenarios, it was decided to adopt an architecture based on web technologies and to create an installer that would create a local web environment by installing local Apache and Tomcat servers, thus enabling the BMS to be run on the desktop.
In 2009, the Bill & Melinda Gates Foundation provided additional funding for the development of the BMS.  A review of the project was carried out in 2011. As a result of this review, it was decided to replace the DMS, which was perceived as being overly abstract in a way that limited performance.  The DMS was replaced with the Natural Diversity and Controlled Vocabulary modules of the Chado schema (http://www.gmod.org/wiki/Chado_Natural_Diversity_Module). The Controlled Vocabulary module was adapted to match the structure of the Crop Ontology as a mechanism for implementing phenotypic traits in a flexible and consistent manner.

In 2014, CIMMYT decided to implement the BMS. Several key design and architectural aspects of the BMS were identified as barriers to the successful adoption at CIMMYT including the lack of a roles and permissions framework and the two database model. The two database model was considered to impose too high of a price in terms of performance and programming complexity and was abandoned in favor of a single database model. The Spring framework for roles and permissions was incorporated and a limited sub-set of BMS functionality was modified accordingly.
During the course of attempting to deploy the BMS at CIMMYT and other larger institutions, a number of performance and stability issues have been encountered.  The BMS requires a generous amount of memory under the best of circumstances but even with very large quantities (16 GB) the system is prone to running out of memory. Several key work flows, i.e. Field Trials and Nurseries, do not scale adequately and performance becomes unacceptably slow as the size increases towards the sizes required by CIMMYT.

Given the stability and performance issues faced by the BMS, the board of directors along with key stakeholders wants to know if these problems are just growing pains that can be addressed incrementally through improvements to the existing system or if there are fundamental problems with the architecture of the system that will prevent us from achieving our goals.  The board’s request for input from outside experts on this question resulted in the organizing of the BMS architectural review.

## Vision of IBP for BMS

From the proposal: “The BMS aims to increase the effectiveness and efficiency of up to 500 plant breeding programs serving smallholder farmers in Sub-Saharan Africa (SSA) and South Asia (SA), with spillovers in other regions of the developing world. Modernization of information management and adoption of best practice in plant breeding programs will significantly enhance crop variety development resulting in greater genetic gains for crop yield and quality, equating to tens of millions of dollars in economic benefits for a range of essential food security crops, with attendant improvement in livelihoods for smallholder farm families and the landless poor who are dependent upon these food crops.”

“Plant breeding programs in developing countries lack critical support functions and the ability to exploit modern breeding technologies, resulting in very low rates of genetic gain for yield and quality delivered to smallholder farmers. One of the key needs of these programs is improved information management and decision support systems…”

Among the organizations with breeding programs serving smallholder farmers in SSA and SA are a number of CG centers including CIMMYT, ICRISAT, CIAT, and IITA.  To effectively support the breeding efforts at these larger institutions requires that the BMS transition from its desktop, single-user, stand-alone roots to being an enterprise application.  This has turned out to be a much more challenging transition than we originally (naively) imagined…

## Adoption of BMS at CIMMYT

In 2014, CIMMYT decided to adopt the BMS. This entails meeting a number of requirements:

*To be used by both the Wheat and Maize breeding programs
*Multiple functional groups: breeding programs, germplasm banks, Seeds of Discovery project
*To accommodate 40 years of historical wheat data
*To handle the full wheat genealogy (approx. 7 million records)
*Pedigrees must be updated when lines and populations are coded or re-named
*Must support multiple pedigree display algorithms (full names, abbreviations)
*Support for large trials
**International wheat trials with 200+ locations, 50 entries, 3 reps, 25+ environmental descriptors, 35+ traits
*Support for large nurseries
**40,000+ entries

A number of issues have been encountered as we try to meet CIMMYT’s requirements:

*Memory usage
*Performance
*Stability

The key question we need to answer is whether there are fundamental aspects of the architecture that will need to be changed to be able to support the enterprise level requirements of CIMMYT.

##Unimplemented functionality that will be needed

In addition to the need for delivering currently implemented functionality at the enterprise level, there are missing functionalities that will need to be implemented as soon as possible.  One important driver for implementing missing functionality is to support the integration of genotypic and phenotypic data for the GOBII project.  Also, there are several high-throughput phenotyping initiatives that would like to use the BMS as a platform for delivering summary data to plant breeders.

Some key functionalities that must be added to the BMS: 

*Support for tracking plants and samples
*Serial data (e.g. time series for disease scores)
*Breeders’ queries, e.g. 
**All yield data for a variety
**Head-to-head comparisons of two or more varieties
**All studies in which a variety has been tested
