# Release process

## Step 1. Tagging the previous version which was released to the client

* Go to [Jenkins](http://ci.leafnode.io/jenkins/). 
* Search for the build named **BMS-TAG-RELEASE**.
* Select Build with Parameters and input the version which you want to tag (version released to the client). For example, _4.0.0.BETA.12_.
* Run the build.
* Go to git and check that the tag was created.

![](https://github.com/IntegratedBreedingPlatform/Documentation/blob/master/images/TaggingBumpingVersion.png)

## Step 2. Bumping the version

* Go to [Jenkins](http://ci.leafnode.io/jenkins/). 
* Search for the build named **BMS-BUMP-VERSION-NUMBER**.
* Select Build with Parameters and input the **oldVersion** and **newVersion** parameters. For example, _4.0.0.BETA.12_ and _4.0.0.BETA.13_.
* Run the build.
* Go to git and check that the version was changed in pom files and committed to master.