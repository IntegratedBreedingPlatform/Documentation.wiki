Client testing is expected to yield bug reports and change requests.  For such cases, QAs would first determine the nature of the reported behavior.

For client found bugs, the following steps would be performed:

* QA would investigate if the behavior is reproducible using the current Test 	Environment based on the steps given by the client. 
* If clients reported it using an old version, QA would investigate if  the behavior is reproducible in both the old version and the current version using the current Test Environment.
* If through the investigation the bug was reproduced (both old and current versions if applicable), then the said QA would submit a Jira Report specifying it as a "Bug". 
* If through the investigation the bug was not reproduced, then further analysis would be needed until all these possible causes have been eliminated:
               a) Additional steps are required to reproduce the bug

               b) Bug is intermitent and would require more investigation

               c) Bug is only reproducible in the client's environment

               d) Bug has been fixed due to changes in the code (possible if old version was used by the client)
   
The same steps would be done for change requests although this time, the reported behavior would be submitted as an "Improvement".