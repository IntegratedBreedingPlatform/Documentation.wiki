Client testing is expected to yield bug reports and change requests.  For such cases, QA would first determine the nature of the reported behavior.

The steps followed to test client reported bugs:

1. Investigate if the bug is reproducible on the current UAT Environment and on the latest master code (in development) using the steps provided by the client
2. (a). If the bug could not be reproduced, request for additional details from the reporter of the bug. 
2. (b). If the bug was reproduced (both old and current versions if applicable), then the said QA would submit a Jira Report specifying it as a "Bug".
3. When the bug could not be reproduced even when we have all the required details, we need to investigate further to verify
2. (a) if the reported bug can only be reproduced on a specific version of the browser, or
2. (b) the reported bug is intermittent. We need to collect error logs when the bug is replicated so it can be investigated by the development team

1. QA would investigate if the behavior is reproducible using the current Test 	Environment based on the steps given by the client. 
2. If clients reported it using an old version, QA would investigate if  the behavior is reproducible in both the old version and the current version using the current Test Environment.
3. If through the investigation the bug was reproduced (both old and current versions if applicable), then the said QA would submit a Jira Report specifying it as a "Bug". 
4. If through the investigation the bug was not reproduced, then further analysis would be needed until all these possible causes have been eliminated:
(a) Additional steps are required to reproduce the bug
(b) Bug is intermitent and would require more investigation
(c) Bug is only reproducible in the client's environment
(d) Bug has been fixed due to changes in the code (possible if old version was used by the client)
   

Client testing is expected to yield bug reports and change requests. For such cases, QAs would first determine the nature of the reported behavior.
The steps followed to test client reported bugs:
•	Investigate if the bug is reproducible on the current UAT Environment and on the latest master code (in development) using the steps provided by the client
o	If the bug could not be reproduced, request for additional details from the reporter of the bug. 
o	If the bug was reproduced (both old and current versions if applicable), then the said QA would submit a Jira Report specifying it as a "Bug". 
•	When the bug could not be reproduced even when we have all the required details, we need to investigate further to verify
o	if the reported bug can only be reproduced on a specific version of the browser, or
o	the reported bug is intermittent. We need to collect error logs when the bug is replicated so it can be investigated by the development team
