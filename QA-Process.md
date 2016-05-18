We have a rapidboard setup for tracking the progress of current sprint tickets. 

* In the Story Rapid Board Workflow, story/bug tickets are first lined up under the "To Do" Status.  From here, a developer would assign a ticket to himself developer and place it under "Development". Once the developer is done with writing the code and unit Tests, a QA would do branch testing for that specific piece of work done.

* A ticket moves from "Development" to "Code Review" when branch testing for the ticket is done and no concerns have been raised. If there are any concerns, then the developer needs to address them and get the ticket branch tested again.

* Once the code has been reviewed for quality, the ticket moves from "Code Review to Waiting in QA". The QA team now looks at all story/bug tickets that are "Waiting for QA" and each member would now choose from the pool of tickets to test, and move them to "In QA".  While under the said status, the QA member performs associated testing applicable to the story and also regression testing to make sure no existing functionality has been broken.

* Once the testing is done from QA and all requirements on the ticket are met as expected, the ticket is moved from "In QA" to "Resolved".

Checklist for QA for testing a ticket:
* Add test scenarios covered on the ticket
* Make sure all requirements specified on the ticket are met
* If testing a UI related fix then test it in all browsers
* When testing a new feature, test the complete module using that feature to look for any regression bugs
* Have any communication with the developer documented on the ticket as comments

