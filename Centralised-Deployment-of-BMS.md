BMS is typically used by individual users (Breeders) by installing it on a local computer/laptop. 

Given most components of BMS are web based applications, it can also be installed on a server and be accessed via browser via a LAN or a WAN (public IP) address. The only limitation of such a deployment is that the thick-client desktop tools such as Breeding View, OptiMAS and MBDT can not be launched by remote users. To access these desktop tools, users must be logged on to the same physical machine where BMS is installed. This limitation can be addressed by web-enabling the desktop tools as well but that is not yet the case.

Assuming this limitation is understood, following are the key steps to create a centralised (aka cloud) deployment of the BMS. We will use v4.x (merged-db) for our example. Centralised deployment of BMS v3.x won't be covered here. BMS installation via installer is currently only supported on Windows. 

1. Download the BMS v4.x installer.
2. Run the installer and follow the wizard prompts. Select at least one crop database to install on the installation components screen.
3. On the **Environment specific parameters** screen, enter the address of the host and the port using which the BMS will be accessed by remote users. e.g. ![InstallationEnvParametersScreen](https://github.com/digitalabs/Documentation/blob/master/images/InstallationEnvParametersScreen.png)
  * Values specified on this screen are used to replace the default web tool URLs - localhost:18080 - in the `workbench.workbench_tool` table.
  * Note that values specified in this screen are only used for web tool URLs. BMS Tomcat internally still runs on the default port 18080. External URL host and port could be different from default and be specified via this screen. For the usual local only installation the default values on this screen are left as is.

4. Make sure the port (default 18080) is allowed on your network firewall.
5. Complete the installation process. Don't start BMS yet.
6. **NOTE: This step applies to BMS versions older than 4.0.2 only. As of 4.0.2, the host and port are not hard coded in property file anymore.**. Assuming the installation process ran successfully, go to the installation directory usually `C:\Breeding Management System` and open file `infrastructure\tomcat\webapps\Fieldbook\WEB-INF\classes\fieldbook.properties` in a text editor. Change values of following properties to replace `localhost` with the hostname we used in step 3.
  * `url.program.locations` 
  * `url.program.breeding.methods`
  * `url.germplasm.import`
  * `url.germplasm.details`
7. Start BMS.
9. Access BMS remotely via a browser using the URL we configured it to use e.g. if the values were as shown in screenshot above URL will be `http://ibws-clone.cloudapp.net:18080/ibpworkbench/main`
8. Create a user and login. Create a program and launch it.
9. Check that all web tools under the *Breeding Activities* and *Information Management* categories in sidebar menu -  such as *Manage Lists* and *Import Germplasm* - can be launched without any HTTP 404 errors.



