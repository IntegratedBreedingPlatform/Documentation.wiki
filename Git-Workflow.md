# Why?
We use the source control system (Git) for
* Collaboration
* Communication
* Maintaining History of changes and
* Debugging

# Core Principles
* We use Git as our source control system. 
* Our workflow is primarily a [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) based on central repository hosted at GitHub. 
* Everyone clones from the central repository and work locally.
* **No work is pushed directly to the master branch**. Work is indcluded into master branch via branch & pull-request review system.
* Everyone synchronizes their work back to the central repository by creating a pull request when all items on the [Development Done Checklist](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Development-Done-Checklist) are satisfied and the work is ready to be reviewed via pull-request for merge into master.
* Everyone keeps their working branch synchronized with master - by merging master into the working branch.
* The master branch on central repository should at all times be in a state ready to compile, build, passing tests, package, deploy and potentially release.
* Keep the history on central repository clean and readable. Master branch must represent the official history of changes clearly.
* Commits must be small and atomic i.e. relate to one and only one clear logical reason for change.
* Avoid big bang massive commits with hundreds of modifications. Breakdown bigger tasks into sub tasks such that each subtask can be completed with small amount of changes in one small commit.
* Commit messages must summarise the changes made and the reasons/intent clearly so that anyone pulling it or looking at history can easily understand why the changes were made.
* No commits should be made without an issue tracking reference number, usually a JIRA ticket number. If an issue does not exist, create one describing the reason why change is needed.
* No commits should be made without name of a code reviewer. No commits should be mage prior to the review i.e. no post commit reviews.
Example commit message format
```
Fixed workbench database connection leak by making sure the connection is closed after use. Also added unit tests for the same.
Issue: BMS-123
Reviewer: Developer Name
```
* Creating a branch per issue or per feature is required. 
* Use meaningful and consist format branch names - usually the issue number like GCP-1234 or a phrase describing the feature e.g. field-data-collection-api.
* To keep the history clean and readable use rebase instead of merge as much as possible (usually when your branch is still local and has **not** been pushed) when pulling work from central repository. **Rebasing must NOT be done on branches once they are pushed.**
* Avoid auto merges
* Tags for releases should follow a consistent naming convention. Use version number of software branch rather than date stamps.
* When pushing to central repository, ensure there is nothing that is your local copy specific that gets pushed. Discard all local/temporary branches/tags etc.
 
## Steps to follow
* Ensure there is a JIRA ticket for the work you are about to begin. Lets say the ticket is BMS-123.
* Create a branch with appropriate name e.g. BMS-123-Keyword where keyword is an easily understood indicator of the work
* Commit atomic units of work in your branch with clear and conscise commit messages.
* Push your branch to remote repository.
* When all the work is complete and is ready for review as per the DoD checklist, [create a pull-request](https://help.github.com/articles/creating-a-pull-request/).
* Pull request will be reviewed by Team NZ, review comments will be provided.
* If there are changes to be made as a result of the review, make them in the same branch and push them. Your changes will become part of the existing pull request (no need to create a new pull request). Comment on the pull request that this has been done so that the reviewer can see them.
* Reviewer will merge the pull request into master once all changes have beeen satisfactorily reviewed and accepted.

# References
* https://www.atlassian.com/git/tutorials/comparing-workflows
* http://git-scm.com/book/en/Git-Branching-Branching-Workflows
* https://sandofsky.com/blog/git-workflow.html