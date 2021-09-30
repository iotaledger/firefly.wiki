Learn how we are using Issues in Firefly to manage our work and tasks. Any body is free to create an issue, but we ask everyone to follow this guide; keeping the project organised and maintainable.

At the bottom you will find a rota of official IF developers assigned to monitoring and triaging new issues for a given week. Feel free to reach out to the developers directly on discord to discuss your issue.

# Opening Issues
## When to open an issue
An issue should represent a discrete piece work that that requires effort to close. I.e. a task to implement a new feature or a bug to debug and squash. Therefor, we ask that an issue is only opened for work that will be done.

We are currently using issues to manage:
* features on our backlog being or to be developed
* enhancements on our backlog being or to be developed
* refactors to existing code
* chores that need completing
* bugs that need investigating and fixing

## When not to open an issue

Issues are not being used to manage:
* feature requests
* feedback
* general discussions

Please use [Discussions](https://github.com/iotaledger/firefly/discussions) to discuss any of the above.

Please **don't** open an issue for **security vulnerabilities**, instead visit our [security policy](https://github.com/iotaledger/firefly/security/policy) to responsibly disclose.

## Creating a new issue
First visit our [open issues](https://github.com/iotaledger/firefly/issues?q=is%3Aopen+is%3Aissue) and search to make sure the issues doesn't already exist.
If you find that the issue already exists, feel free to leave a comment and add to the discussion.

If the issue does not exist, then create a [new issue](https://github.com/iotaledger/firefly/issues/new/choose) filling in the respective template, and assign the appropriate labels and priority level.

**We ask that all issues are written in _English_.**

## Issue Priority
We can use the below priority levels to categories issues:
* Priority 1: A complete application down situation or single critical system down with potentially high financial impact.
* Priority 2: A major component of the user's ability to operate the application is affected. Some aspects of the application can continue but it's a major problem.
* Priority 3: The core functionality is unaffected but the issue is affecting efficient operation by one or more people.
* Priority 4: The issue is an inconvenience or annoying but there are clear workarounds or alternates.
* Priority 5: The issue is a background or planned task and will be addressed when time permits or on the planned date.

Use the below matrix to help you determine the priority level of an issue:
|               | High Urgency  | Medium Urgency | Low Urgency |
|:-------------:|:-------------:|:--------------:|:-----------:|
|  **High Impact**  |       Priority 1      |       Priority 1       |      Priority 2     |
| **Medium Impact** |       Priority 2      |       Priority 3       |      Priority 3     |
|   **Low Impact**  |       Priority 3      |       Priority 4       |      Priority 4     |

## Issue Labels
Please ensure all issues have a _**type**_ and _**priority**_ label, additional labels can be added where deemed appropriate.

### Type Labels
* `feat`: Introduces a new feature
* `enhancement`: Enhancement of an existing feature
* `refactor`: Improvements made to existing code
* `chore`: Modifies documentation, cleaning dependencies, or other housekeeping-like tasks
* `bug`: Failure that needs investigating or fixing

### Priority Labels
* `p1`: Priority 1
* `p2`: Priority 2
* `p3`: Priority 3
* `p4`: Priority 4
* `p5`: Priority 5

### Status Labels
* `duplicate`: This issue already exists
* `wontfix`: This issue will not be worked on
* `do not merge` Do not merge this issue into any working branch
* `help needed`: Help from community is desired for this issue

# Working on Issues
When working on an issue you need to:
* Assign yourself to the issue
* Ensure labels are correct
* Ensure priority level is correct

# Closing Issues
## When to close an issue
Close an issue and guide author to correct place; if:
* The issue is a feature requests, feedback, or general discussions
* The issue is a disclosure of a security vulnerability

Close an issue labeled feat, enhancement, refactor or chore; if:
* The task has been completed and associated PR has been merged
* The task will no longer be completed and deemed unnecessary
* The task is a duplicate of an existing issue

Close an issue labeled bug; if:
* The bug has been fixed and associated PR has been merged
* The bug will not be fixed
* The investigation is complete and bug is deemed not repeatable

# Issue Triage Rota
|Week Commencing|Week Ending|Developer|Lead|
|---|---|---|---|
|27/09/2021|03/10/2021|Matt|Charlie|
|04/10/2021|10/10/2021|Nicole|Umair|
|11/10/2021|17/10/2021|Amadeo|Charlie|
|18/10/2021|24/10/2021|Begoña|Umair|