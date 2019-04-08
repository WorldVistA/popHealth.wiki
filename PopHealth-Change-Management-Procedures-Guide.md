### How Are the Changes Made to popHealth?

popHealth is an open source project.  Changes to popHealth can occur from requests made to the popHealth Steering Work Group and implemented by members of the popHealth Developer group.  However, a significant number of changes are result of code contributions made by the members of the popHealth community.  In those cases, the changes follows the Code Submission Workflow process to receive the approval and commit to the master branch of the popHealth source code repository.

**Steering Work Group**

Change Request
Assigning Priority
Assess Development Cost
Change Approval



## Change Implementation

### Code Submision Workflow
**Create fork from the Master branch to start a feature branch**

* Small size feature update (~ preferably less than 100 lines of code)
* Follow Github Coding Style Guides - https://github.com/styleguide.  This include CSS, JavaScript, and Ruby code style guide.   Enforce coding style using jscs :Javascript, CSSLint:CSS, Robocop:Ruby style checker.
* Proper attribution based on Apache 2 licensing
* Include unit tests and functional tests
* Run coverage tool to show a minimum of 50% test coverage
* Documentation – updates to be incorporated into the User Guide, Installation, or Software Design if required
* Pass all unit and functional tests including regression tests on Travis or comparable CI framework

**Create pull request for the feature branch**

* Complete and mark off the submission checklist – include reports, documentation, tests, etc.

**Code review of feature branch pull request**

* Verify completion of pull request checklist by reviewer
* Perform minimum set of functional tests by two Beta sites
* Approve the pull request by at least two other reviewers – credential based on meritocracy

**Commit feature branch**
* Commit feature branch to the Master branch by one of the two designated repository administrators.

### Versioning

PopHealth versions are created for each minor and major releases.  The releases are published on the Github site - https://github.com/OSEHRA/popHealth/releases. Release notes are published for each major releases.  For minor release, a short description is provided to indicate the changes made for the minor release.