This page describes the procedures to follow for developers who contribute code to the OTM-DE-Compiler project.  These procedures assume that contributors are familiar with the Git command-line interface.  Please review the [Git Tutorials](https://www.atlassian.com/git/tutorials/) prior to developing or submitting code for this project.

The development process includes four primary procedures for developing and submitting new code:

1. [Creating a Development Branch](#creating-a-development-branch)
1. [Incorporating Changes From Others](#incorporating-changes-from-others)
1. [Submitting Contributions](#submitting-contributions)
1. [Integrating New Contributions](#integrating-new-contributions) _(Contribution Managers only)_

The OTM-DE-Compiler GitHub project contains two common branches that are shared by all developers:

* **master** - The `master` branch always contains the latest development submissions, and is used by Contribution Managers for incorporating new changes into the codebase.  Contributors should NOT submit (push) new code directly to the `master` branch.

* **releases** - The `releases` branch is used by contribution managers to tag official releases of the OTM-DE compiler code.

###Creating a Development Branch
Rather than developing new code directly on the `master` branch, contributors should create a separate development branch (often referred to as a "tracking branch").  Developers who are working on multiple unrelated features or bug fixes should generally implement each change on a separate development branch.

To create a development/tracking branch, run the following commands:
> `$> cd <OTM-DE-Compiler Root Directory>`
>
> `$> git branch <branch-name>`
>
> `$> git checkout <branch-name>`

Generally speaking, branch names should follow the convention `<userid>-<feature-or-bug-name>`.  This will help contribution managers quickly identify the author and purpose of development branches that are pushed to the GitHub repository.

Note that prior to creating and checking out a new development branch, contributors must either commit or stash all local changes in their workspace.  See the Git Tutorial for more information on [committing](http://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) and/or [stashing](http://git-scm.com/book/en/v1/Git-Tools-Stashing) local changes.

###Incorporating Changes From Others
While developing code on their local development branches, contributors will occasionally need to merge code from the `master` branch into their local branch(es) to incorporate changes submitted by other contributors.  Merging new code from the `master` branch can be accomplished with the following steps:

1. Commit all local changes on your local tracking branch by running:
> `$ git commit -m "your comments here..."`
	
1. Run the following commands:
> `$ git checkout master`
>
> `$ git pull origin`
>
> `$ git checkout <tracking branch name>`
>
> `$ git merge master`

1. If any merge conflicts exist, resolve them using a Git merge tool (e.g. [Meld](http://meldmerge.org/))

1. For each file with a merge conflict run...
> `$ git add <filename>`

1. Run the command-line build to ensure there are no compilation or test failures.
> `$ mvn clean install`
	
1. Make any changes that are required to address compilation and/or test failures and re-run the command-line build until it runs clean.

1. Commit all changes merged from the master branch:
> `$ git add -A .`
>
> `$ git commit -m "Rebased code from master branch."`


###Submitting Contributions
Once the development of a new bug fix or feature is complete, development branches are pushed to the GitHub repository where they are reviewed and integrated into the `master` branch via the GitHub pull request process.  This is accomplished with the following steps:

1. Push your tracking branch to GitHub by running the following command.  DO NOT MERGE YOUR CODE DIRECTLY ONTO THE MASTER BRANCH.
> `$ git push origin <branch-name>`

1. Login to GitHub and create a pull request for the branch that you just pushed
    * Select the Pull Requests tab on the right side of the page
    * Click the `New Pull Request` button
    * Select the tracking branch that you just pushed to GitHub
    * On the Comparing Changes screen, click the `Create Pull Request` button
    * Be sure to enter a detailed description of the changes before creating the pull request.
	
1. Ensure that the pull request contains a notice that "This pull request can be automatically merged."  If it does not, you must merge all changes from `master` into your local tracking branch and re-push your tracking branch to GitHub.

1. Contact one of the Contribution Managers to let them know that your code is ready for review and integration into the `master` branch.


###Integrating New Contributions
When new pull requests are submitted, it is the responsibility of the Contribution Manager to review the changes and integrate them into the `master` branch.

1. Ensure that the pull request can be automatically merged.  If not, the Contribution Manager (or the submitting Contributor) must checkout the tracking branch locally and merge all changes from the 'master' branch prior to proceding.  See [Incorporating Changes From Others](#incorporating-changes-from-others) for more details.
	
1. Review the changes to ensure that they are well-formed, and that they address the stated intent of the change(s) being submitted.  If necessary, recommend changes to the originator by adding comments to the pull request.

1. Checkout the tracking branch locally and run a maven command-line build to ensure that all tests run green.

1. Add the milestone for the next product release to the pull request.

1. Click the `Merge Pull Request` button to merge the changes into the `master` branch.

1. Close the pull request by clicking the `Close Pull Request` button at the bottom of the pull request page.
