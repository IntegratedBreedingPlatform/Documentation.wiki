BMS is typically used by individual users (Breeders) by installing it on a local computer/laptop. 

Given most components of BMS are web based applications, it can also be installed on a server and be accessed via browser via a LAN or a WAN (public IP) address. The only limitation of such a deployment is that the thick-client desktop tools such as Breeding View, OptiMAS and MBDT can not be launched by remote users. To access these desktop tools, users must be logged on to the same physical machine where BMS is installed. This limitation can be addressed by web-enabling the desktop tools as well but that is not yet the case.

Assuming this limitation is understood, following are the key steps to create a centralised (aka cloud) deployment of the BMS. We will use v4.x (merged-db) for our example. Centralised deployment of BMS v3.x won't be covered here. BMS installation via installer is currently only supported on Windows. 

1. Download the BMS v4.x installer.
2. Run the installer and follow the wizard prompts.
3. On the **Environment specific parameters** screen, enter the address of the host and the port using which the BMS will be accessed by remote users. e.g. ![InstallationEnvParametersScreen](https://www.dropbox.com/s/da4bwyma4bv08eo/InstallationEnvParametersScreen.png)
4. Make sure the port (default 18080) is allowed on your network firewall.
5. TODO add remaining instructions for properties file changes..



