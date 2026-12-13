# Full-Stack QA / SDET Learning Handbook

**Learner:** Sourabh\
**Career goal:** Full-Stack QA / SDET\
**Current level:** Beginner in JavaScript/TypeScript, Playwright, API
testing and Git\
**Study time:** 6--8 hours per week\
**Last updated:** 13 December 2026

> This is the running handbook for the learning journey. It records
> concepts taught, commands used, practical exercises, troubleshooting
> notes and revision questions. Each new lesson will be added to this
> master document.

------------------------------------------------------------------------

# Learning roadmap and progress

  -----------------------------------------------------------------------
  Lesson                 Topic                    Status
  ---------------------- ------------------------ -----------------------
  1                      Development environment  Covered
                         and automation           
                         foundations              

  2                      Git fundamentals         Completed

  3                      GitHub and remote        Completed
                         repositories             

  4                      Branches, Pull Requests  In progress ---
                         and merge conflicts      practical PR exercise
                                                  to verify

  5                      HTML, CSS and the DOM    Upcoming

  Later                  JavaScript/TypeScript,   Planned
                         API testing, Playwright, 
                         framework design, CI/CD  
                         and AI-assisted testing  
  -----------------------------------------------------------------------

## Current environment

  ---------------------------------------------------------------------------
  Tool                           Observed status
  ------------------------------ --------------------------------------------
  Windows PowerShell             Available

  Visual Studio Code             Installed; version observed: 1.147.0

  Node.js                        Installed; version observed: v24.23.0

  npm                            Not currently recognised; Node.js
                                 installation needs administrator-assisted
                                 repair/reinstallation

  Git                            Installed; version observed:
                                 2.56.1.windows.2

  Git Credential Manager         Installed; version observed: 3.1.0

  GitHub account                 Available

  GitHub repository              `https://github.com/SKankekar/qa-learning`

  Local learning folder          `C:\Users\sourabh.kankekar\qa-learning`
  ---------------------------------------------------------------------------

**Note:** npm is not required for the Git lessons. When administrator
access is available, repair/reinstall Node.js with npm selected, reopen
PowerShell and verify `node --version`, `npm --version` and
`npx --version`.

------------------------------------------------------------------------

# Lesson 1 --- Development environment and automation foundations

## 1. What is software test automation?

Software test automation uses code and tools to execute test scenarios
and verify application behaviour automatically.

### Manual testing

-   A tester performs actions manually.
-   The tester checks the application's behaviour.
-   Repetitive scenarios must be repeated by a person.

### Automation testing

-   A tester writes scripts to perform actions.
-   Scripts execute test scenarios.
-   Assertions check whether actual results match expected results.
-   Results can be recorded and reported automatically.

A simplified login test might do the following:

``` text
Open website
Enter email
Enter password
Click Login
Verify that the dashboard is visible
```

This is a conceptual workflow, not executable code.

## 2. Essential development tools

  ---------------------------------------------------------------------
  Tool                               Purpose
  ---------------------------------- ----------------------------------
  Visual Studio Code                 Code editor for writing and
                                     managing files

  Terminal / PowerShell              Execute commands

  Node.js                            Runtime for executing JavaScript
                                     outside a browser

  npm                                Package manager for JavaScript
                                     packages and dependencies

  Git                                Version control system

  GitHub                             Online platform for hosting Git
                                     repositories and collaboration
  ---------------------------------------------------------------------

## 3. What is a terminal?

A terminal lets us communicate with the operating system by entering
commands. We are using Windows PowerShell.

Useful PowerShell commands:

  Command               Purpose
  --------------------- ------------------------------------
  `Get-Location`        Display the current directory
  `Get-ChildItem`       List files and folders
  `mkdir folder-name`   Create a directory
  `cd folder-name`      Change directory
  `code .`              Open the current folder in VS Code

## 4. What is Node.js?

Node.js is a JavaScript runtime environment. It allows JavaScript
programs to run outside a web browser.

## 5. What is npm?

npm is the package manager commonly used with Node.js. It can install
packages, manage project dependencies and run project scripts.

Example:

``` powershell
npm install
```

**Environment note:** Node.js was detected on the machine, but `npm` was
not recognised. The Node.js installation directory shown in PowerShell
contained `node.exe` but did not show the usual npm command files.
Reinstallation or repair with administrator access is planned.

------------------------------------------------------------------------

# Lesson 2 --- Git fundamentals

## 1. What is Git?

Git is a distributed version control system. It tracks changes to
project files and maintains a history of those changes.

Developers use Git to:

-   Track code modifications.
-   Restore earlier versions.
-   Create separate development branches.
-   Collaborate with other developers.
-   Review who changed what and when.
-   Maintain project history.

## 2. Git vs GitHub

  ---------------------------------------------------------------------
  Git                                GitHub
  ---------------------------------- ----------------------------------
  Version control system             Online platform for hosting Git
                                     repositories

  Runs locally on a computer         Hosts repositories online

  Tracks changes and history         Supports sharing, collaboration
                                     and code review

  Can be used without GitHub         Uses Git repositories
  ---------------------------------------------------------------------

## 3. The three areas in the basic Git workflow

### Working directory

The project folder where files are created and modified.

### Staging area

The place where selected changes are prepared for the next commit.

### Local repository

The repository history where commits are saved.

### Workflow

``` text
Working directory
      |
      | git add
      v
Staging area
      |
      | git commit
      v
Local repository
      |
      | git push
      v
Remote repository (for example, GitHub)
```

## 4. Important Git commands

  Command                     Purpose
  --------------------------- -------------------------------------------
  `git init`                  Initialise a Git repository
  `git status`                Show repository status
  `git add filename`          Stage a specific file
  `git add .`                 Stage changes under the current directory
  `git commit -m "message"`   Save staged changes as a commit
  `git log --oneline`         Show compact commit history
  `git branch`                List local branches
  `git branch -M main`        Rename the current branch to `main`
  `git remote -v`             Show configured remote repositories

## 5. What is a commit?

A commit is a saved snapshot of staged project changes. It has an
identifier, author information, a timestamp, a message and a reference
to the project snapshot.

Example:

``` powershell
git commit -m "Add JavaScript fundamentals"
```

Good commit messages briefly describe the change. For example:

-   `Add login test scenarios`
-   `Update API test documentation`
-   `Fix navigation assertion`

## 6. What is the `.git` folder?

Running `git init` creates a hidden `.git` directory. It stores Git's
internal repository data, configuration, references and history.

Do not delete `.git` casually. Removing it removes the local repository
metadata and history.

## 7. Checking repository status and history

``` powershell
git status
git log --oneline
```

Example status:

``` text
On branch main
nothing to commit, working tree clean
```

This means the current branch is `main` and there are no uncommitted
changes.

Example history:

``` text
5150b30 Initial project commit
```

The first value is the abbreviated commit identifier, followed by the
commit message.

------------------------------------------------------------------------

# Lesson 3 --- GitHub and remote repositories

## 1. What is a remote repository?

A remote repository is a version of a Git repository hosted somewhere
other than the local computer, such as GitHub.

-   **Local repository:** stored on the laptop.
-   **Remote repository:** hosted online.

## 2. What is `origin`?

`origin` is the conventional name given to the primary remote
repository.

Example:

``` powershell
git remote add origin https://github.com/USERNAME/qa-learning.git
```

Here, `origin` is the remote's nickname and the URL identifies the
remote repository.

## 3. Important remote commands

  ---------------------------------------------------------------------
  Command                            Purpose
  ---------------------------------- ----------------------------------
  `git remote -v`                    Display remote URLs

  `git remote add origin URL`        Add a remote

  `git push`                         Upload local commits

  `git pull`                         Fetch and integrate remote changes

  `git fetch`                        Download remote updates without
                                     integrating them into the current
                                     branch

  `git clone URL`                    Create a local copy of an existing
                                     remote repository
  ---------------------------------------------------------------------

## 4. What is the `main` branch?

`main` is a commonly used default branch name. It generally represents
the primary development line of a repository.

## 5. GitHub authentication

GitHub does not accept a normal account password for HTTPS Git
operations. Git Credential Manager can use browser-based authentication.

Commands used:

``` powershell
git credential-manager --version
git config --global credential.helper manager
git push -u origin main
```

The browser sign-in completed successfully on the learning machine.

**Security:** Never share passwords or Personal Access Tokens in chat,
screenshots, source files or commits. Do not commit credentials to a
repository.

## 6. What does `git push -u` mean?

``` powershell
git push -u origin main
```

-   `git push`: upload commits.
-   `origin`: destination remote.
-   `main`: destination branch.
-   `-u`: set the upstream tracking relationship.

After upstream tracking is configured, a plain `git push` is usually
sufficient for that branch.

## 7. First successful GitHub push

The terminal showed:

``` text
[new branch] main -> main
branch 'main' set up to track 'origin/main'.
```

This confirmed that the local `main` branch was uploaded to GitHub and
configured to track `origin/main`.

Repository:

`https://github.com/SKankekar/qa-learning`

------------------------------------------------------------------------

# Lesson 4 --- Branches, Pull Requests and merge conflicts

**Status:** Theory covered; practical branch and Pull Request workflow
is awaiting verification.

## 1. What is a Git branch?

A branch is an independent line of development in a Git repository. It
lets a developer work on a change without directly changing the main
development line.

Examples:

-   `main`
-   `feature/login-tests`
-   `feature/api-tests`
-   `bugfix/login-error`

## 2. Why use branches?

-   Protect the main branch from unfinished changes.
-   Develop features independently.
-   Allow multiple people to work in parallel.
-   Review changes before merging.
-   Experiment without directly changing the stable branch.

## 3. Important branch commands

  ---------------------------------------------------------------------
  Command                            Purpose
  ---------------------------------- ----------------------------------
  `git branch`                       List local branches

  `git branch feature-name`          Create a branch

  `git switch branch-name`           Switch to a branch

  `git switch -c feature-name`       Create a branch and switch to it

  `git merge branch-name`            Merge the named branch into the
                                     current branch

  `git branch -d branch-name`        Delete a branch that Git considers
                                     safely merged

  `git push -u origin branch-name`   Push a branch and set upstream
                                     tracking
  ---------------------------------------------------------------------

Important distinction:

-   `git branch feature-name` creates a branch but does not switch to
    it.
-   `git switch -c feature-name` creates the branch and switches to it.

## 4. What is a feature branch?

A feature branch is a branch used for a specific feature, improvement or
fix.

Example:

``` powershell
git switch -c feature/git-branch-practice
```

## 5. What is a Pull Request?

A Pull Request (PR) is a request to review and merge changes from one
branch into another.

Example:

-   Base branch: `main`
-   Compare branch: `feature/git-branch-practice`

A PR supports:

-   Code review.
-   Discussion and comments.
-   Requests for changes.
-   Approvals.
-   Automated checks.
-   Merging.

Typical GitHub steps:

1.  Push the feature branch.
2.  Open the repository on GitHub.
3.  Choose **Compare & pull request**.
4.  Set base to `main` and compare to the feature branch.
5.  Add a clear title and description.
6.  Create the Pull Request.
7.  Review the diff and checks.
8.  Merge when the changes are ready and required approvals/checks are
    satisfied.

## 6. What is merging?

Merging combines changes from one branch into another.

Example of a local merge:

``` powershell
git switch main
git merge feature/login-tests
```

This merges `feature/login-tests` into the currently checked-out `main`
branch.

For the learning exercise, the intended workflow is to merge using
GitHub's Pull Request interface.

## 7. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes.
For example, two branches may change the same line in different ways.

Illustrative conflict:

``` text
<<<<<<< HEAD
const timeout = 5000;
=======
const timeout = 10000;
>>>>>>> feature/update-timeout
```

-   `<<<<<<< HEAD`: beginning of the current branch's conflicting
    content.
-   `=======`: separator between the versions.
-   `>>>>>>> feature/update-timeout`: end of the incoming branch's
    conflicting content.

To resolve it:

1.  Inspect both versions.
2.  Decide what the correct final code should be.
3.  Edit the file and remove the conflict markers.
4.  Save the file.
5.  Stage the resolved file.
6.  Complete the merge or rebase operation that was in progress.

For a merge conflict:

``` powershell
git add filename
git commit
```

Git may provide a default merge commit message. Follow the instructions
shown by Git for the operation in progress.

**Important:** Do not blindly choose one side. Understand both changes
and verify that the final result is correct.

## 8. What is `git diff`?

`git diff` displays changes between versions or comparison points.

``` powershell
git diff
```

-   Lines beginning with `+` are additions.
-   Lines beginning with `-` are deletions.

It is useful for reviewing changes before staging or committing.

## 9. Typical team workflow

``` text
main
  |
  | Create feature branch
  v
feature/login-tests
  |
  | Write code and run tests
  | git add
  | git commit
  | git push
  v
Create Pull Request
  |
  | Code review and automated checks
  v
Merge into main
```

## 10. Practical exercise

Use the existing learning repository:

``` powershell
cd C:\Users\sourabh.kankekar\qa-learning
```

Check the current branch:

``` powershell
git branch
```

Create a feature branch:

``` powershell
git switch -c feature/git-branch-practice
```

Add this section to `README.md`:

``` markdown
## Git Learning

I have learned:

- Git fundamentals
- GitHub repositories
- Git branches
- Feature branches
```

Inspect the change:

``` powershell
git status
git diff
```

Stage and commit:

``` powershell
git add README.md
git commit -m "Add Git branch learning notes"
```

Push the feature branch:

``` powershell
git push -u origin feature/git-branch-practice
```

Then create a Pull Request on GitHub with:

-   Base: `main`
-   Compare: `feature/git-branch-practice`

Review and merge the PR. Finally, verify that the changes are present on
`main`.

## 11. Common beginner mistakes

  ---------------------------------------------------------------------
  Mistake                            Better practice
  ---------------------------------- ----------------------------------
  Working directly on `main` for     Use a feature branch when the team
  every task                         workflow calls for it

  Forgetting to push the branch      Push before creating a PR

  Writing unclear commit messages    Describe the change briefly

  Merging without reviewing          Inspect the PR diff and checks

  Ignoring conflict markers          Resolve the conflict deliberately
                                     and test the result

  Forgetting which branch is active  Run `git branch` or `git status`
                                     before editing
  ---------------------------------------------------------------------

## 13. Local branches vs. remote branches

Git keeps track of branches in two places:

-   **Local branch:** exists on your computer. You can see it with
    `git branch`.
-   **Remote branch:** exists on GitHub (or another remote server). You
    can see its tracking reference with `git branch -r`.

Deleting a local branch does **not** delete the branch on GitHub.
Deleting a branch on GitHub does **not** automatically delete your local
branch.

### Delete a merged branch from GitHub

First, switch to `main` and update it:

``` powershell
git switch main
git pull origin main
```

Then delete the remote feature branch:

``` powershell
git push origin --delete feature/home-work
git push origin --delete feature/git-branch-practice
```

A successful deletion prints a message similar to:

``` text
- [deleted] feature/home-work
```

Only delete feature branches after confirming their work has been merged
and you no longer need them. Never delete the repository's default
`main` branch.

### Delete the local copies too

After switching to `main`, delete the local feature branches:

``` powershell
git branch -d feature/home-work
git branch -d feature/git-branch-practice
```

The `-d` option is the safer delete option: Git checks whether the
branch has been merged. If Git refuses, do not immediately force-delete
it; first investigate why.

### Verify and clean up stale remote-tracking references

``` powershell
git branch
git branch -r
git fetch --prune
git branch -r
git status
```

-   `git branch` lists local branches.
-   `git branch -r` lists remote-tracking branches known to your local
    repository.
-   `git fetch --prune` removes stale remote-tracking references for
    branches that have already been deleted on the server. It does
    **not** delete branches from GitHub.
-   `git status` confirms the current branch and whether the working
    tree is clean.

Expected branch listings after both feature branches are deleted:

``` text
git branch
* main
```

``` text
git branch -r
origin/main
```

### Delete a branch using the GitHub website

1.  Open the repository on GitHub.
2.  Open the **Branches** page.
3.  Find the feature branch under your branches.
4.  Click its trash/delete icon and confirm.
5.  Refresh the page to verify it is gone.

Keep `main`, which is the default branch.

### Important lesson from the handbook exercise

A Pull Request being merged does not automatically mean every branch has
been deleted. A merged feature branch can remain visible on GitHub until
someone deletes it. In our exercise, PR #3 merged `feature/home-work`
into `main`; the branch still appeared on the Branches page because it
had not yet been deleted from the remote repository.

## 12. Interview revision questions

**Q1. What is the difference between Git and GitHub?**\
Git is a version control system. GitHub is an online platform for
hosting Git repositories and collaborating.

**Q2. Why do we use feature branches?**\
To isolate work and avoid putting unfinished changes directly into the
main development line.

**Q3. What is a Pull Request?**\
A request to review and merge changes from one branch into another.

**Q4. What is a merge conflict?**\
A situation where Git cannot automatically combine changes and needs a
person to resolve them.

**Q5. What is the difference between `git merge` and `git push`?**\
`git merge` integrates changes between branches. `git push` uploads
local commits to a remote repository.

------------------------------------------------------------------------

# Running command reference

## Everyday Git workflow

``` powershell
git status
git add .
git commit -m "Describe the change"
git push
```

## Repository information

``` powershell
git log --oneline
git branch
git remote -v
```

## Branch workflow

``` powershell
git switch -c feature/my-change
git status
git diff
git add .
git commit -m "Add my change"
git push -u origin feature/my-change
```

## Useful reminders

1.  Git and GitHub are different.
2.  `git add` stages changes.
3.  `git commit` saves staged changes in local history.
4.  `git push` uploads commits.
5.  `git pull` fetches and integrates remote changes.
6.  `.git` stores repository metadata and history.
7.  `origin` is a conventional remote name.
8.  `main` is a common default branch.
9.  A Pull Request is for proposing, reviewing and merging changes.
10. A merge conflict must be resolved carefully.

------------------------------------------------------------------------

# Handbook update policy

At the end of each lesson, add:

1.  Lesson title, date and status.
2.  Concepts and definitions.
3.  Commands and code examples.
4.  Practical exercise and expected outcome.
5.  Errors encountered and their fixes.
6.  Knowledge-check questions and corrections.
7.  Interview questions and revision points.
8.  Updated roadmap progress.

Keep this as one master Markdown file named `QA-Learning-Notes.md`. When
a new lesson is completed, produce an updated complete version so the
learner can replace the previous file in the `qa-learning` folder and
commit the update to GitHub.

## Branch deletion and cleanup

``` powershell
git switch main
git pull origin main
git branch -d feature/branch-name
git push origin --delete feature/branch-name
git fetch --prune
git branch
git branch -r
git status
```
