# Git Workflow for `create-vm-using-terraform`

## Purpose

This document explains the clean, recommended Git and GitHub workflow for the project:

```text
create-vm-using-terraform
```

The workflow starts by creating the repository on GitHub, cloning it to macOS using SSH, creating a development branch from `main`, adding files, committing changes, pushing the branch, creating a Pull Request, merging into `main`, synchronizing the local repository, and deleting the completed development branch.

This guide intentionally contains only the normal workflow. Troubleshooting and error scenarios are maintained separately.

---

## Tested Environment

| Component | Configuration |
|---|---|
| Hardware | Apple Mac M5 Pro |
| Operating System | macOS Tahoe 26.6.1 |
| Architecture | Apple Silicon |
| Shell | Zsh |
| Git | 2.55.0 |
| Git hosting | GitHub |
| Git transport | SSH |

---

# 1. Workflow Overview

The complete workflow is:

```text
GitHub
  |
  | Create repository
  v
create-vm-using-terraform
  |
  | Clone using SSH
  v
Local Mac
  |
  | main
  v
Create development branch
  |
  | git-install-dev
  v
Add files
  |
  v
Review changes
  |
  v
Commit
  |
  v
Push branch
  |
  v
Create Pull Request
  |
  v
Review
  |
  v
Merge into main
  |
  v
Pull latest main
  |
  v
Delete completed branch
```

---

# 2. Prerequisites

Before starting, verify that Git is installed:

```bash
git --version
```

Verify your Git configuration:

```bash
git config --global --get user.name
git config --global --get user.email
```

Configure `main` as the default branch for newly initialized repositories:

```bash
git config --global init.defaultBranch main
```

Verify:

```bash
git config --global --get init.defaultBranch
```

Expected:

```text
main
```

---

# 3. Verify GitHub SSH Authentication

This project uses SSH to communicate with GitHub.

Test the SSH connection:

```bash
ssh -T git@github.com
```

A successful authentication confirms that the Mac can communicate with GitHub using the configured SSH key.

The repository SSH URL used by this project is:

```text
git@github.com:skalyanapu-sre/create-vm-using-terraform.git
```

> Use the plain SSH URL in Terminal. Do not copy Markdown `mailto:` formatting into Git commands.

---

# 4. Create the Repository on GitHub

Sign in to GitHub and create a new repository.

Use:

```text
Repository name: create-vm-using-terraform
```

Recommended configuration:

```text
Visibility: Private
Add README: Yes
```

Adding the README during repository creation gives the repository an initial commit and a valid `main` branch before cloning.

Do not place secrets, passwords, SSH private keys, cloud credentials, or local Terraform state in the repository.

After creating the repository, its SSH clone address should be:

```text
git@github.com:skalyanapu-sre/create-vm-using-terraform.git
```

---

# 5. Create a Local Git Workspace

Create a directory that will contain Git repositories:

```bash
mkdir -p ~/Documents/git
```

Move into it:

```bash
cd ~/Documents/git
```

Verify:

```bash
pwd
```

The path should end with:

```text
Documents/git
```

---

# 6. Clone the Repository Using SSH

Clone the GitHub repository:

```bash
git clone git@github.com:skalyanapu-sre/create-vm-using-terraform.git
```

Git creates:

```text
create-vm-using-terraform/
```

Move into the repository:

```bash
cd create-vm-using-terraform
```

Verify:

```bash
pwd
```

---

# 7. Verify the Clone

Check Git status:

```bash
git status
```

Expected structure:

```text
On branch main
Your branch is up to date with 'origin/main'.
```

Check the current branch:

```bash
git branch --show-current
```

Expected:

```text
main
```

Check local and remote branches:

```bash
git branch -a
```

Check the configured remote:

```bash
git remote -v
```

Expected remote:

```text
origin  git@github.com:skalyanapu-sre/create-vm-using-terraform.git (fetch)
origin  git@github.com:skalyanapu-sre/create-vm-using-terraform.git (push)
```

Because the repository was cloned, Git automatically configures `origin`.

There is no need to manually run:

```bash
git remote add origin ...
```

after a normal clone.

---

# 8. Open the Repository in VS Code

From the repository directory:

```bash
code .
```

VS Code opens:

```text
create-vm-using-terraform
```

The integrated VS Code Terminal can now be used for all Git commands.

---

# 9. Update `main` Before Starting Work

Always start new work from the latest `main`.

Switch to `main`:

```bash
git switch main
```

Fetch and integrate the latest changes:

```bash
git pull origin main
```

Verify:

```bash
git status
```

Expected:

```text
On branch main
Your branch is up to date with 'origin/main'.
```

---

# 10. Create the Development Branch

Create the branch from the updated `main`:

```bash
git switch -c git-install-dev
```

This command:

1. Creates `git-install-dev`.
2. Creates it from the current `main` commit.
3. Switches the working directory to the new branch.

Verify:

```bash
git branch
```

Expected:

```text
* git-install-dev
  main
```

Also verify:

```bash
git branch --show-current
```

Expected:

```text
git-install-dev
```

---

# 11. Add Project Documentation or Other Files

For example, if the Git installation document is:

```text
git_install_on_mac_os.md
```

place it inside the repository.

A more structured documentation layout is recommended:

```bash
mkdir -p docs
```

Move the document into the documentation directory:

```bash
mv git_install_on_mac_os.md docs/git_install_on_mac_os.md
```

The repository can then look like:

```text
create-vm-using-terraform/
├── README.md
└── docs/
    └── git_install_on_mac_os.md
```

Check Git status:

```bash
git status
```

---

# 12. Create `.gitignore` Before Terraform Development

Before adding Terraform files, create a root `.gitignore`.

Example:

```gitignore
# Terraform working directory
.terraform/

# Terraform state
*.tfstate
*.tfstate.*

# Terraform plans
*.tfplan

# Local Terraform variables
*.tfvars
*.tfvars.json

# Allow safe example configuration
!terraform.tfvars.example

# Environment files
.env
.env.*

# SSH and private keys
*.pem
*.key
*.p12
*.pfx

# macOS
.DS_Store

# Logs
*.log
```

This protects common local and sensitive files from accidental commits.

---

# 13. Review Files Before Staging

Check:

```bash
git status
```

Review unstaged changes:

```bash
git diff
```

For new untracked files, inspect them directly before adding them.

The objective is to verify that only intended project content will enter Git.

---

# 14. Stage a Specific File

For the Git installation document:

```bash
git add docs/git_install_on_mac_os.md
```

If `.gitignore` was also created:

```bash
git add .gitignore
```

Check:

```bash
git status
```

Files under:

```text
Changes to be committed
```

are staged for the next commit.

---

# 15. Review Staged Changes

Before every commit:

```bash
git diff --cached
```

Review the output carefully.

Confirm that the commit does not include:

```text
Passwords
Access tokens
SSH private keys
Cloud credentials
Terraform state
Secret variable files
Environment secrets
Private certificates
```

---

# 16. Commit the Change

Commit the documentation:

```bash
git commit -m "docs: add macOS Git installation guide"
```

If the commit also introduces repository ignore rules, a separate commit can be used:

```bash
git commit -m "chore: add repository ignore rules"
```

Small, focused commits are easier to review.

---

# 17. Verify the Commit

Show recent commits:

```bash
git log --oneline --decorate -5
```

Show the branch graph:

```bash
git log --oneline --graph --decorate --all --max-count=10
```

The logical history should resemble:

```text
* documentation commit (git-install-dev)
* repository initial commit (main)
```

The development branch should be based directly on the `main` history.

---

# 18. Push the Development Branch

Push `git-install-dev` to GitHub:

```bash
git push -u origin git-install-dev
```

The `-u` option establishes the upstream relationship:

```text
local git-install-dev
        |
        v
origin/git-install-dev
```

Future pushes from this branch can use:

```bash
git push
```

---

# 19. Verify the Remote Branch

Run:

```bash
git branch -a
```

Expected structure:

```text
* git-install-dev
  main
  remotes/origin/HEAD -> origin/main
  remotes/origin/git-install-dev
  remotes/origin/main
```

---

# 20. Verify Branch Differences Before the Pull Request

Fetch the latest remote references:

```bash
git fetch origin
```

Check that the feature branch shares history with `main`:

```bash
git merge-base origin/main origin/git-install-dev
```

The command should return a commit hash.

Display commits that are on `git-install-dev` but not on `main`:

```bash
git log --oneline origin/main..origin/git-install-dev
```

You should see the documentation commit.

Display the file differences:

```bash
git diff origin/main...origin/git-install-dev
```

This is a useful local review before creating the Pull Request.

---

# 21. Create the Pull Request in GitHub

Open the repository on GitHub.

Select:

```text
Pull requests
```

Then:

```text
New pull request
```

Choose:

```text
base: main
compare: git-install-dev
```

The important relationship is:

```text
git-install-dev
      |
      | Pull Request
      v
     main
```

Do not compare:

```text
base: main
compare: main
```

because that compares the same branch to itself.

Review the changed files.

Click:

```text
Create pull request
```

---

# 22. Pull Request Title

Recommended title:

```text
docs: add macOS Git installation guide
```

A concise description can be:

```markdown
## Summary

Adds the macOS Git installation and Git workflow documentation.

## Changes

- Adds macOS Git setup documentation.
- Documents the SSH-based GitHub workflow.
- Documents branch, commit, push, PR, merge, and cleanup steps.
```

Then create the Pull Request.

---

# 23. Review the Pull Request

On the Pull Request page, review:

```text
Conversation
Commits
Checks
Files changed
```

The **Files changed** section should contain only the intended modifications.

For the documentation branch, expected files might include:

```text
docs/git_install_on_mac_os.md
.gitignore
```

depending on what was intentionally committed.

---

# 24. Merge the Pull Request

After the Pull Request is approved and any required checks pass, merge the branch into `main`.

For a small documentation change, use:

```text
Squash and merge
```

Then confirm the merge.

Conceptually:

```text
main
  |
  +----------------------+
                         |
                  git-install-dev
                         |
                         | Pull Request
                         |
                         v
                       Merge
                         |
                         v
                       main
```

---

# 25. Delete the Remote Development Branch

After a successful merge, GitHub can display:

```text
Delete branch
```

Delete:

```text
git-install-dev
```

The branch is no longer needed after the work has been merged.

---

# 26. Synchronize the Local Repository

Return to the VS Code Terminal.

Switch to `main`:

```bash
git switch main
```

Pull the merged changes:

```bash
git pull origin main
```

Verify:

```bash
git status
```

Expected:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---

# 27. Verify the Merged File

Check the documentation directory:

```bash
ls -lh docs/
```

The merged file should now exist on `main`:

```text
git_install_on_mac_os.md
```

Review recent commits:

```bash
git log --oneline --decorate -5
```

---

# 28. Delete the Local Development Branch

After confirming that the Pull Request was merged and `main` is updated:

```bash
git branch -d git-install-dev
```

Clean stale remote references:

```bash
git fetch --prune
```

Verify:

```bash
git branch -a
```

The expected final branch state is:

```text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

---

# 29. Final Repository Structure

At this stage, a clean repository may look like:

```text
create-vm-using-terraform/
├── .gitignore
├── README.md
└── docs/
    └── git_install_on_mac_os.md
```

The Terraform project will later expand this structure.

---

# 30. Recommended Workflow for Every New Change

Do not make normal project changes directly on `main`.

Start every new change with:

```bash
git switch main
git pull origin main
```

Create a new branch:

```bash
git switch -c <branch-name>
```

Make the required changes.

Review:

```bash
git status
git diff
```

Stage intended files:

```bash
git add <file>
```

Review staged changes:

```bash
git diff --cached
```

Commit:

```bash
git commit -m "<clear-commit-message>"
```

Push:

```bash
git push -u origin <branch-name>
```

Then follow:

```text
Create Pull Request
        |
        v
Review Changes
        |
        v
Merge into main
        |
        v
git switch main
        |
        v
git pull origin main
        |
        v
Delete completed branch
```

---

# 31. Recommended Branch Naming

Use branch names that explain their purpose.

Examples:

```text
docs/git-installation
feature/virtualbox-vm
feature/terraform-structure
feature/docker-install
feature/vscode-remote-ssh
fix/virtualbox-networking
chore/repository-structure
```

For the current documentation workflow:

```text
git-install-dev
```

is acceptable.

---

# 32. Recommended Commit Message Style

Use concise commit messages that explain the change.

Examples:

```text
docs: add macOS Git installation guide
docs: add Git workflow documentation
chore: add repository ignore rules
chore: create Terraform project structure
feat: add VirtualBox VM provisioning
feat: configure Ubuntu VM
feat: install Docker on Ubuntu VM
fix: correct VirtualBox network configuration
```

A common structure is:

```text
<type>: <description>
```

Useful types include:

```text
feat
fix
docs
chore
refactor
test
ci
```

---

# 33. Security Rules

Never commit:

```text
Passwords
Personal access tokens
SSH private keys
Cloud access keys
Terraform state files containing sensitive values
Real secret variable files
Environment secrets
Private certificates
```

Keep real Terraform variables local:

```text
terraform.tfvars
```

Commit only safe examples:

```text
terraform.tfvars.example
```

The example file should contain placeholders rather than real infrastructure values.

---

# 34. Commands Reference

## Clone

```bash
git clone git@github.com:skalyanapu-sre/create-vm-using-terraform.git
```

## Enter Repository

```bash
cd create-vm-using-terraform
```

## Current Status

```bash
git status
```

## Current Branch

```bash
git branch --show-current
```

## Update Main

```bash
git switch main
git pull origin main
```

## Create Branch

```bash
git switch -c git-install-dev
```

## Stage File

```bash
git add <file>
```

## Review Staged Changes

```bash
git diff --cached
```

## Commit

```bash
git commit -m "docs: add macOS Git installation guide"
```

## Push

```bash
git push -u origin git-install-dev
```

## Display Branches

```bash
git branch -a
```

## Display Commit Graph

```bash
git log --oneline --graph --decorate --all
```

## Update Main After Merge

```bash
git switch main
git pull origin main
```

## Delete Local Branch

```bash
git branch -d git-install-dev
```

## Remove Stale Remote References

```bash
git fetch --prune
```

---

# 35. Final Validation

After the Pull Request has been merged and the development branch has been cleaned up, run:

```bash
git branch --show-current
git status
git remote -v
git branch -a
git log --oneline --decorate -5
```

The final state should be:

```text
Current branch: main
Working tree:   clean
Remote:         origin
Local branch:   main
Remote branch:  origin/main
```

---

# 36. Project Workflow Summary

```text
1. Create create-vm-using-terraform on GitHub
             |
             v
2. Clone with SSH
             |
             v
3. cd create-vm-using-terraform
             |
             v
4. Verify main
             |
             v
5. Pull latest main
             |
             v
6. Create git-install-dev
             |
             v
7. Add files
             |
             v
8. git status / git diff
             |
             v
9. git add
             |
             v
10. git diff --cached
             |
             v
11. git commit
             |
             v
12. git push
             |
             v
13. Create Pull Request
             |
             v
14. Review Files changed
             |
             v
15. Squash and merge
             |
             v
16. Delete remote branch
             |
             v
17. git switch main
             |
             v
18. git pull origin main
             |
             v
19. Delete local branch
             |
             v
20. git fetch --prune
```

---

## Document Information

```text
Project: create-vm-using-terraform
Purpose: Standard Git and GitHub workflow
Transport: SSH
Primary branch: main
Development branch example: git-install-dev
```

This workflow should be followed before beginning the Terraform and VirtualBox implementation.
