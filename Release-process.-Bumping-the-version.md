# Release process

![](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/TaggingBumpingVersion1.png)

## Step 1. Bumping the version

* Go to [Jenkins](http://ci.leafnode.io/). 
* Search for the build named **BMS-BUMP-VERSION-NUMBER**.
* Select Build with Parameters and input the **newVersion** parameter. For example, 8.4
* Run the build.
* Go to git and check that the version was changed in pom files and committed to master.

## Step 2. Tagging the version

* Go to [Jenkins](http://ci.leafnode.io/). 
* Search for the build named **BMS-TAG-RELEASE**.
* Select Build with Parameters and input the version which you want to tag (version released to the client). For example, _4.0.0.BETA.12_.
* Run the build.
* Go to git and check that the tag was created.

## Step 3. Build Docker Image
* Go to [Jenkins](http://ci.leafnode.io/).
* Search for the build named **BMS-BuildDockerImage**.
* Enter the name of the tag (version) to build docker image for and run the build. The Docker Image is automatically uploaded to DockerHub (ibpbms/bmsapp).

## Step 4. Deploying to IBP test servers
* Go to [Jenkins](http://ci.leafnode.io/).
* Search for the build named **BMS-DeployDockerImage**.
* Specify the version of BMS Docker Image and the server test instance to deploy to. Run the build.
* Once the build has passed, open the link to the application on the IBP UAT/BrAPI server, login, check that everything is ok.

## Step 5. Delivering zip files
* Go to [Jenkins](http://ci.leafnode.io/).
* Search for the build named **BMS-CREATE-ZIP**.
* Build with parameters twice (for release and cimmyt profiles).
* Go to the ran build -> Pipeline Steps -> Allocate node: Start -> Workspace
* Download 2 zip files (e.g. _4.0.0.BETA.12-cimmyt.zip_ and _4.0.0.BETA.12-release.zip_)
* Unpack the zip locally as well as key WAR files inside. Open MANIFEST.MF and compare the git revision number against what is expected.
* For sprint-internal releases, we upload to [Google Drive]( https://drive.google.com/drive/u/2/folders/15t6YqxymgeM4zjMPb-GiLIaFEy2G2-tI).
* For public releases, we upload to Amazon S3 server:
1.  Open CyberDuck to access amazon server. Connect to Amazon S3 server (more info [here](https://leafnode.atlassian.net/wiki/spaces/GCP/pages/5014020/Build+and+File+Servers#BuildandFileServers-AmazonS3)).
2. Go to the folder **Leafnode/installerdata/[version_number]**. Copy https links to the zips with right click.
3. Update the confluence [page](https://ibplatform.atlassian.net/wiki/spaces/DEV/pages/25854037/Installation+files). Add the info about the new version as per template. Add the https links to the files.

## Step 6. Update SwaggerHub API documentation
Upload new version to https://app.swaggerhub.com/apis/ibp_bms/BMSAPI

# Troubleshooting
Some files can be cached in TOMCAT\work\Catalina\localhost, causing problems (See [BMS-4835](https://leafnode.atlassian.net/browse/BMS-4835))

If this happens, [some people suggest to delete the work folder](https://github.com/Esri/geoportal-server/wiki/Clear-the-Tomcat-Work-Folder).
