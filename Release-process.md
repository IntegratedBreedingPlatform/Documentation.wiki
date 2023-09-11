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
  * If the version contains a new mandatory property in a property file that is being injected (see **Troubleshooting** section), edit this file and add the property.

## Step 5. Delivering zip files
* Go to [Jenkins](http://ci.leafnode.io/).
* Search for the build named **BMS-CREATE-ZIP**.
* Build with parameters (e.g. profile=release, branch=19.4.1, buildByTagName=true)
* Go to the ran build -> Pipeline Steps -> Allocate node: Start -> Workspace
* Download the zip file (e.g. _19.4.1-release.zip_)
* Unpack the zip locally as well as key WAR files inside. Open MANIFEST.MF and compare the git revision number against what is expected.
* For sprint-internal releases, we upload to [Google Drive](https://drive.google.com/drive/folders/15t6YqxymgeM4zjMPb-GiLIaFEy2G2-tI).
* For public releases, we upload to Amazon S3 server:
  1.  Open CyberDuck to access amazon server. Connect to Amazon S3 server (more info [here](https://leafnode.atlassian.net/wiki/spaces/GCP/pages/5014020/Build+and+File+Servers#BuildandFileServers-AmazonS3)).
  2. Go to the folder **Leafnode/installerdata/[version_number]**. Copy https links to the zips with right click.
  3. Update the confluence [page](https://ibplatform.atlassian.net/wiki/spaces/DEV/pages/25854037/Installation+files). Add the info about the new version as per template. Add the https links to the files.

## Step 6. Update SwaggerHub API documentation
Upload new version to https://app.swaggerhub.com/apis/ibp_bms/BMSAPI

# Troubleshooting

| Problem | Solution |
| --- | ----------- |
| Some files can be cached in TOMCAT\work\Catalina\localhost, causing problems (See [BMS-4835](https://leafnode.atlassian.net/browse/BMS-4835)) | If this happens, [some people suggest to delete the work folder](https://github.com/Esri/geoportal-server/wiki/Clear-the-Tomcat-Work-Folder). |
| Fieldbook module fail to start, error messages in log about missing properties. | fieldbook.properties is usually [injected with custom properties](https://github.com/IntegratedBreedingPlatform/DockerCompose/commit/b9f8bb1d9f88cd07372d8c8e9834077b7f7a7a38). If fieldbook.properties is present in files.txt, then new properties must be manually added to it: e.g in UAT, go to multi/custom/fieldbook.properties and edit accordingly |
| When deploying docker to a server via [BMS-DeployDockerImage](https://ci.leafnode.io/job/BMS-DeployDockerImage/). This error may occur if the server doesn't have credentials to pull the bms docker image from docker repo `Pulling bmsapp... unauthorized: incorrect username or password` | Connect to the target server via SSH using ec2-user account, then execute `docker login` command. Specify the docker username and password. |




