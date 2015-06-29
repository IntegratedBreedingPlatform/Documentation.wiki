//TODO Add the fork/pull workflow section for teams external to Leafnode.

# Why?
We use the source control system (Git) for
* Collaboration
* Communication
* Maintaining History of changes and
* Debugging

# Core Principles
* We use Git as our source control system. 
* Our workflow is primarily a [centralised workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow) with some elements of [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) - based on central repository hosted at GitHub. 
* Everyone clones from the central repository and work locally.
* Everyone synchronizes their work back to the central repository by pushing to it only once the code is peer reviewed and all items on the [Development Done Checklist](https://github.com/IntegratedBreedingPlatform/Documentation/wiki/Development-Done-Checklist) are satisfied.
* Everyone keeps their local copy synchronized with the new changes pushed to central repository by pulling regularly.
* The master branch on central repository should at all times be in a state ready to compile, build, passing tests, package, deploy and potentially release.
* Keep the history on central repository clean and readable. Master branch must represent the official history of changes clearly.

# Operational Ground Rules
* Do not push anything to the central master branch until the changes are in a ready to compile, build, passing tests, package, deploy and potentially release.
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
* Creating a branch per issue or per feature is highly recommended. 
* Use meaningful and consist format branch names - usually the issue number like GCP-1234 or a phrase describing the feature e.g. field-data-collection-api.
* Use the --no-ff flag when merging feature or issue branches into master. This causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward which avoids losing information about the historical existence of a branch and groups together all commits that together added a feature or fix to an issue. 
* To keep the history clean and readable use rebase instead of merge as much as possible (usually when your branch is still local and has not been pushed) when pulling work from central repository. Rebasing must not be done on branches once they are pushed.
* Avoid auto merges
* Tags for releases should follow a consistent naming convention. Use version number of software branch rather than date stamps.
* When pushing to central repository, ensure there is nothing that is your local copy specific that gets pushed. Discard all local/temporary branches/tags etc.

# References
* https://www.atlassian.com/git/tutorials/comparing-workflows
* http://git-scm.com/book/en/Git-Branching-Branching-Workflows
* https://sandofsky.com/blog/git-workflow.html