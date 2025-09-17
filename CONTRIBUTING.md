# How to report issues

Before reporting an issue on GitHub, ensure that:
* You are using the latest released version of Rizin or the latest version from git.
* You are using a clean installation
* The issue has not already been reported

When the above conditions are met, feel free to submit an issue, trying to
be as precise as possible. If possible, provide the problematic binary, the
steps to reproduce the error, and a backtrace in case of a `SEGFAULT`. Try to
follow the default issue template. Any information will help fix the
problem.

# How to contribute

There are a few guidelines that we ask contributors to follow to keep the
codebase consistent and clean.

## Getting Started

* Make sure you have a GitHub account and a solid understanding of `git`.
* Fork the repository on GitHub.
* Create a topic branch from `dev`. Please avoid working directly on the `dev` branch.
* Make commits of logical units.
* Be sure to follow the coding style (more on this in [DEVELOPERS.md][]).
* Submit a Pull Request (PR) on GitHub.
* When relevant, write a test in the `test/` directory.

## Rebasing onto updated dev

Occasionally, your PR will lag behind `dev` and have merge conflicts.

To update your branch (e.g., `my-awesome-feature`), you must *rebase* it
onto the latest `rizinorg/dev` and then *force-push* the result to your
fork.

#### Step 1: Switch to `dev` branch.
```sh
$ git checkout dev
```
#### Step 2: Pull new commits published to the `rizinorg` repo.
```sh
$ git pull https://github.com/rizinorg/rizin
```
#### Step 3: Switch back to `my-awesome-feature` branch.
```sh
$ git checkout my-awesome-feature
```
#### Step 4: Rebase the `my-awesome-feature` branch.
```sh
$ git rebase dev
```
Optionally, use the alternative mode "interactive rebase". It allows
to `squash` your commits all into one, reorder, reword them, etc.
```sh
$ git rebase -i dev
```
Follow the `git` instructions when conflicts arise.

#### Step 5: Publish your updated local branch.
```sh
$ git push -f
```
The `-f` (force) flag is needed because `git` commits are immutable;
rebasing creates new versions of them. Git needs confirmation to destroy
the previous versions.

If you are afraid to use `--force` and risk losing your work (do
backups!), try *merging `dev` into your branch* instead of rebasing onto
it. This is discouraged, as it produces an ugly and hard-to-maintain
commit history.

## Commit message rules

When committing your changes to the repository, please follow these rules
to make the `git` history more readable and consistent:

* Capitalize the first letter of the commit message.
* Be short and concise; the entire concept must fit on one line.
* If a command is inlined, use backticks.
* For extra details, add an empty line and use an asterisk-based list below.
* Use the present tense (e.g., 'Add' instead of 'Added', 'Fix' instead of 'Fixed' or 'Fixes').

# Additional resources

 * [README.md][]
 * [DEVELOPERS.md][]

[README.md]: https://github.com/rizinorg/rizin/blob/dev/README.md
[DEVELOPERS.md]: https://github.com/rizinorg/rizin/blob/dev/DEVELOPERS.md

If you need more confidence in your `git` skills, check out this quick guide:
<https://learnxinyminutes.com/docs/git/>
