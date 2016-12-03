**PAGE IN PROGRESS**

**NOTE:** These instructions were originally posted on the [IBP Confluence](https://ibplatform.atlassian.net/wiki/display/docs/BMS+Database+Configuration+for+Rules-Based+Naming) site. Going forward, we will maintain this document here.

Name generation for advanced lines and crosses is based on rules that are currently managed in the Breeding Methods table of the BMS database. Similar to the Seed Source string generation that is described [here](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/How-to-Customize-the-Seed-Source-format), rules may consist of process codes that will be replaced during the generation of the name, and literal characters that are inserted into the string as they are shown in the methods table configuration file.

Process codes are small pieces of logic that the BMS system uses to retrieve or generate a value that is inserted into the name string. The list of process codes currently supported in the BMS is available [here](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Process-Codes-Available-for-Use-in-Name-Generation)

The BMS ships with a [default configuration of the Breeding Methods table](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Default-Methods-Table-Configuration) that includes naming rules for selected breeding methods.

Naming rules can be customized by [modifying the configuration of the Breeding Methods table](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Configuring-the-Methods-Table-to-Customize-Name-Generation).

## Crossing Methods that Can be Assigned by the Default Algorithm
If the user does not explicitly specify the breeding method to be applied when crosses are created, the BMS will base the method on the status of the parents. In this scenario, the following breeding methods may be applied:

* 101 Single cross
* 102 Three-way cross
* 103 Double cross
* 106 Complex cross
* 107 Backcross

Naming rules should be configured for these methods as well as any others that will be used for crosses in order for automated cross name generation to work.