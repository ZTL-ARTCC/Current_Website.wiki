### Links
* [Storyboard](https://github.com/orgs/ZTL-ARTCC/projects/1)

### Development Process
1. Story is written and added to backlog. An effort point estimation should be assigned by the person writing the story from the Fibonacci sequence (0.5, 1, 2, 3, 5, 8, 13)
    * Stories with an estimated effort of 8 or 13 should be split into multiple stories
    * Acceptance criteria should be criteria for the story to be considered complete
    * Dev notes should be detailed enough so that any dev can begin the work on the right track, but should not complete the work
    * Use the [story template](https://github.com/ZTL-ARTCC/Current_Website/wiki/Story-Template)
1. Story is picked up for dev work and is moved into "In Dev" on the storyboard
    * Commits should begin with the story number and explain what the commit does in short detail - i.e. `#123 A description of what this commit does`
    * When the story involves creation of a new blade or modification of an existing blade, the dev responsible for the work is also responsible for creating/modifying applicable browser tests. Basic view tests are now in use for each blade, but should be expanded to test the full UX.
1. Once development for a story is complete, a PR should be opened with the story referenced in the PR using a closing word
    * Move the story into "PR" on the storyboard
    * The branch name and PR should be included in the story
    * Under "QA notes", include anything important to be aware of when testing the story
    * Under "Deployment notes", include anything important to be aware of when deploying the story
1. The story should be picked up for QA and reviewed and tested
    * The dev picking up the story for QA should reassign the story to themselves and move it into "QA" on the storyboard
    * The story should be tagged with the appropriate QA environment if it is deployed to one. Verify the selected QA environment is not in use before deploying to a QA environment [here](https://github.com/orgs/ZTL-ARTCC/projects/1/views/2). Don't forget to remove the tag when you have finished testing in the QA environment
    * **ALL CODE MUST BE REVIEWED** by a member of the code review team. DO NOT review or merge PRs unless you are a member of the code review team.
    * Automated browser testing should be used as part of the QA process either locally or by using the GH workflow.
1. Once a review and QA testing is complete
    * Approve the PR
    * Move the story into "accepted"
    * Tag yourself as the one accepting the story in the story next to "_Accepted By_"
1. The dev that completed the work can now merge the story into `main`
1. Deployments from `main` occur every Monday morning at 07:00 eastern time, unless otherwise coordinated