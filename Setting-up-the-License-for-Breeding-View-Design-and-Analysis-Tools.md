## Introduction

The BMS contains two components that require additional licensing:

* **BVDesign**, which is the engine that generates randomized designs in the Trial Manager. 
* **Breeding View**, which is a Windows-based application for data analysis that runs locally for the user. It must be installed locally by each user. 

Both applications require a license account to be established with VSNi, the developer of both applications. Along with the license account, VSNI will provide a license file that must be installed with the BMS to facilitate communication with the licensing management server. One license account and file is used for both applications. The license file will need to be installed both on the server that is running the BMS, as well as on the local computer of each user who wishes to run the analysis tools. 

Currently, the license is checked each time either application is used, so you will need to have an active internet connection in order to generate designs or perform data analysis.

### Setting up BVDesign on the Server

**BVDesign** will be set up on the server automatically as part of the BMS installation process (**confirm**). You will need to perform these configuration steps after installation:

1. Request a license from VSNi (**details pending**).
2. Once your license account is set up, and you have received your vsni.lic file, copy the file to the bin folder of the BVDesign installation. 
3. Ensure that the ports specified with your licensing information are open using ls15.rlmcloud.com. (**needs further details on how to do this**)
 
Please note: The latest version (as of December 2016) can be downloaded from: http://cdn.vsni.co.uk/downloads/breedingview/release1.6/1.6-18590/windows/BVDesign-x64v1.6-18590.zip. If you find that your installation is missing any runtime libraries, you should be able to install them via the redistributable package (x64): https://www.microsoft.com/en-gb/download/details.aspx?id=15336

### Downloading Breeding View 

the Breeding View analysis tools must be installed locally by each user who wants to perform analysis. The latest version (as of December 2016) can be downloaded from: http://cdn.vsni.co.uk/downloads/breedingview/release1.6/1.6-18590/windows/BreedingView-x64v1.6-18590.zip. 

(**Licensing details pending**)

Please refer to these [additional details](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Running-the-Breeding-View-Analysis-Tools-Locally) for background on how to work with Breeding View on your local computer. 