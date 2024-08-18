This guide will teach you how to create your first pull request (PR) on GitHub. Follow these steps to contribute to a repository effectively.

## Step 1: Clone the Repository
Every repository you clone locally will either have a `main` branch or, in some cases, a branch named `master.` Let's consider a real task to explain the process of making a PR.
Suppose you've been assigned a JIRA ticket or a story (e.g., JIRA123 with a description saying, "add a button that searches the product in the database when clicked").

## Step 2: Pull the Latest Changes
After cloning the repo to your local machine, pull the latest changes to ensure you're working with the most recent code.
git pull
This command, `git pull`, is crucial as it fetches the latest changes, making you feel prepared and up-to-date.

## Step 3: Create a New Branch
Create a new branch from `main` (or `master`). Name the branch related to your JIRA ticket with a short description for identification.

`git checkout -b <branch_name>`

For example:

`git checkout -b jira123-add-button-search-database`

Now, you have your branch and can start working on it.
Step 4: Make Your Changes
Add the features or fix the bugs as required. Adding a proper commit message to your branch is essential so your teammates can review it.
Adding Files
Add the files you want to merge with the `main` (or `master`) branch:

`git add <file_name>`

The changes are now staged and ready to receive a commit message.
Writing a Commit Message
Follow these examples for clear and readable commit messages:
- Feature developed: `feat(JIRA123): button searches product database on click.`
- Bug fix: `fix(JIRA123): add button now works when clicked.`

## Step 5: Rebase Your Branch
Rebasing your branch with the `main` branch is important to avoid merge conflicts. This is because other developers may have made changes to the same files, and rebasing ensures that your changes are applied on top of the latest changes from the 'main' branch, reducing the likelihood of conflicts.

`git pull --rebase origin main`

If there are any merge conflicts, Git will prompt you to resolve them. You can do this by opening the conflicting files, resolving the differences, and then committing the changes. Once the conflicts are resolved, you can continue with the rebase process.

## Step 6: Push Your Changes
Push your branch to GitHub:

With the `git push origin main <branch_name>` command, you can confidently push your branch to GitHub, knowing that your changes are being shared.

## Step 7: Create a Pull Request on GitHub
* Log in to GitHub and open the repository.
* Click on "Compare & pull request."
Ensure you add a proper description so your teammates understand your changes. You can also add a screenshot or a video clip for a better explanation.
Once you've clicked 'Create pull request' and added your team members as reviewers, you've accomplished a significant step in the process.

## Step 8: Address Review Comments
If there are any comments, make the required changes and commit them to the same branch.

## Step 9: Merge the PR
Once approved, merge the PR into the `main` (or `master`) branch.
Congratulations! You've successfully created your first pull request on GitHub.

