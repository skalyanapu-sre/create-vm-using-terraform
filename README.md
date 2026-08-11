# Git Setup and First-Time GitHub Workflow on macOS

## Purpose

This guide explains how to install Git on macOS, configure it correctly, create a local repository, connect it to a new GitHub repository, use a development branch, create a Pull Request, merge the change into `main`, and clean up the branch.

It is written for someone performing the complete Git workflow for the first time.

> **Tested environment**
>
> | Component | Tested Configuration |
> |---|---|
> | Hardware | Apple Mac M5 Pro |
> | Operating System | macOS Tahoe 26.6.1 |
> | Architecture | Apple Silicon |
> | Shell | bash |
> | Git | 2.55.0 |
>
> Commands may also work on other supported macOS versions, but installed versions and command output can differ.

---

## Repository Used in This Guide

Project name:

```text
create-vm-by-terraform
```

Recommended local location:

```text
~/Documents/git/create-vm-by-terraform
```

The examples intentionally use generic values. Do not place personal credentials, private keys, access tokens, passwords, or workstation-specific secrets in repository documentation.

---

## Workflow Overview

The workflow is:

```text
Install Git
    |
    v
Configure Git
    |
    v
Create local repository
    |
    v
Create initial commit on main
    |
    v
Create empty remote repository
    |
    v
Connect local repository to remote
    |
    v
Push main
    |
    v
Create git-install-dev
    |
    v
Add documentation
    |
    v
Commit and push feature branch
    |
    v
Create Pull Request
    |
    v
Review and merge
    |
    v
Update local main
    |
    v
Delete feature branch
```

---

# 1. Check Whether Git Is Installed

Open **Terminal** and run:

```bash
git --version
```

If Git is installed, output will resemble:

```text
git version 2.55.0
```

If the command is not found, install Git using one of the methods below.

---

# 2. Install Git on macOS

## Option A — Install with Homebrew

This is the recommended method for a development workstation.

First check whether Homebrew is already installed:

```bash
brew --version
```

If Homebrew is available, install Git:

```bash
brew update
brew install git
```

Verify:

```bash
git --version
```

Check which Git executable is active:

```bash
which git
```

On Apple Silicon with Homebrew, a typical path is:

```text
/opt/homebrew/bin/git
```

You can also see every Git executable available in your shell:

```bash
type -a git
```

## Option B — Install Apple Command Line Tools

If Homebrew is not being used, macOS can install Git through Apple's developer command-line tools.

Run:

```bash
xcode-select --install
```

Complete the macOS installation dialog, then verify:

```bash
git --version
```

Check the active developer tools path:

```bash
xcode-select -p
```

---

# 3. Configure Git Identity

Git records an author name and email address with every commit.

Use your own values locally:

```bash
git config --global user.name "YOUR FULL NAME"
git config --global user.email "YOUR_EMAIL_ADDRESS"
```

Verify:

```bash
git config --global --get user.name
git config --global --get user.email
```

The email value must be a plain email address.

Do not paste Markdown email syntax into the command.

Incorrect:

```text
[email@example.com](mailto:email@example.com)
```

Correct format:

```text
email@example.com
```

---

# 4. Configure `main` as the Default Branch

Set `main` as the default branch name for future repositories:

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

# 5. Create the Local Project Directory

Create the project directory:

```bash
mkdir -p ~/Documents/git/create-vm-by-terraform
cd ~/Documents/git/create-vm-by-terraform
```

Verify your location:

```bash
pwd
```

The path should end with:

```text
Documents/git/create-vm-by-terraform
```

---

# 6. Initialize the Git Repository

Run:

```bash
git init
```

If the repository was initialized before `main` was configured globally, rename the current branch:

```bash
git branch -M main
```

Check the current branch:

```bash
git branch --show-current
```

Expected:

```text
main
```

Check repository status:

```bash
git status
```

For a new repository, Git should report:

```text
On branch main

No commits yet
```

---

# 7. Why `git branch` May Show Nothing Initially

Immediately after `git init`, this command:

```bash
git branch
```

may display nothing.

This does not necessarily mean that the repository is broken.

A brand-new repository has no commit yet, so the branch reference may not appear in the normal branch listing.

Use:

```bash
git branch --show-current
```

If it returns:

```text
main
```

the current branch is configured correctly.

Also verify:

```bash
git status
```

After the first commit exists, this command:

```bash
git branch
```

should display:

```text
* main
```

The `*` identifies the currently checked-out branch.

---

# 8. Create a Clean Base Commit on `main`

A Pull Request needs a base branch. For a brand-new repository, create a small initial commit on `main`.

Create a root README:

```bash
echo "# create-vm-by-terraform" > README.md
```

Check:

```bash
git status
```

Stage only the README:

```bash
git add README.md
```

Review the staged content:

```bash
git diff --cached
```

Commit:

```bash
git commit -m "chore: initialize repository"
```

Verify:

```bash
git log --oneline
```

Now:

```bash
git branch
```

should show:

```text
* main
```

---

# 9. Create the Remote Repository

Create a new empty repository in GitHub named:

```text
create-vm-by-terraform
```

For an existing local project, do not initialize the remote repository with additional files such as a README, `.gitignore`, or license.

The goal is to start with an empty remote repository and push the local history to it.

---

# 10. Connect the Local Repository to the Remote

Check whether a remote already exists:

```bash
git remote -v
```

If nothing is displayed, no remote is configured.

Choose **one** connection method.

## SSH format

```bash
git remote add origin git@github.com:<account-name>/create-vm-by-terraform.git
```

Use SSH only after GitHub SSH authentication has been configured on the Mac.

## HTTPS format

```bash
git remote add origin https://github.com/<account-name>/create-vm-by-terraform.git
```

Do not place passwords, access tokens, or other credentials directly in the remote URL.

Verify:

```bash
git remote -v
```

Expected structure:

```text
origin  <repository-url> (fetch)
origin  <repository-url> (push)
```

---

# 11. Avoid Copying Markdown Into Git Commands

Commands copied from formatted chat, email, or documentation can sometimes contain Markdown syntax.

For example, do not use a value that looks like:

```text
[git@github.com](mailto:git@github.com):...
```

Git needs the plain repository URL.

SSH URLs use this structure:

```text
git@github.com:<account-name>/<repository-name>.git
```

HTTPS URLs use this structure:

```text
https://github.com/<account-name>/<repository-name>.git
```

Always verify the configured value:

```bash
git remote -v
```

---

# 12. Correct an Incorrect Remote URL

If `origin` exists but points to the wrong repository, do not add another `origin`.

Update the existing remote:

```bash
git remote set-url origin <correct-repository-url>
```

Verify:

```bash
git remote -v
```

---

# 13. Unlink the Remote Repository

Removing a remote does not delete local files, branches, or commits.

To unlink `origin`:

```bash
git remote remove origin
```

Verify:

```bash
git remote -v
```

If no output is returned, the local repository is no longer connected to a remote.

To reconnect later:

```bash
git remote add origin <repository-url>
```

---

# 14. Push `main` for the First Time

After the correct remote has been configured:

```bash
git push -u origin main
```

The `-u` option establishes an upstream relationship between:

```text
local main
```

and:

```text
origin/main
```

After this first push, normal pushes from `main` can use:

```bash
git push
```

Check tracking information:

```bash
git branch -vv
```

---

# 15. Create the Development Branch

The Git installation documentation should be developed on a feature branch rather than directly on `main`.

Create:

```bash
git switch -c git-install-dev
```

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

# 16. Add the Existing Markdown File to the Development Branch

Recommended documentation location:

```text
docs/GIT_INSTALLATION_MACOS.md
```

Create the documentation directory if necessary:

```bash
mkdir -p docs
```

If the Markdown file already exists inside the repository as an **untracked file**, do not delete it. Switching branches does not remove an untracked file.

Verify:

```bash
git status
```

You may see:

```text
Untracked files:
    docs/GIT_INSTALLATION_MACOS.md
```

That is the desired state before committing it on `git-install-dev`.

If the file is currently outside the repository, copy it into `docs/` only after switching to `git-install-dev`.

Example pattern:

```bash
cp <source-file> docs/GIT_INSTALLATION_MACOS.md
```

Verify:

```bash
ls -lh docs/GIT_INSTALLATION_MACOS.md
```

---

# 17. Stage the Documentation File

Do not automatically use:

```bash
git add .
```

when you only intend to commit one file.

Stage the specific document:

```bash
git add docs/GIT_INSTALLATION_MACOS.md
```

Check:

```bash
git status
```

Review exactly what will enter the commit:

```bash
git diff --cached
```

This review step is important because it helps prevent accidental commits of local or sensitive files.

---

# 18. Commit the Documentation

Commit with a clear message:

```bash
git commit -m "docs: add macOS Git installation guide"
```

Verify:

```bash
git log --oneline --decorate -5
```

The feature branch should now be one commit ahead of `main`.

You can visualize the history with:

```bash
git log --oneline --graph --decorate --all
```

The logical structure should resemble:

```text
* documentation commit (git-install-dev)
* initial repository commit (main)
```

---

# 19. Push the Development Branch

Push the branch:

```bash
git push -u origin git-install-dev
```

After the first push, later pushes from this branch can use:

```bash
git push
```

Verify remote branches:

```bash
git branch -a
```

You should see local and remote references for both branches.

---

# 20. Create the Pull Request

Open the remote repository in GitHub.

Create a Pull Request with:

```text
Base branch:    main
Compare branch: git-install-dev
```

Recommended title:

```text
docs: add macOS Git installation guide
```

A concise description can explain that the change adds:

```text
- Git installation steps for macOS
- Git identity configuration
- Default main branch configuration
- First-time repository initialization
- Remote repository connection and removal
- Feature branch workflow
- Pull Request workflow
- Basic security and troubleshooting guidance
```

Create the Pull Request.

---

# 21. Review the Pull Request

Before merging, inspect the **Files changed** section.

For this documentation change, the Pull Request should primarily contain:

```text
docs/GIT_INSTALLATION_MACOS.md
```

Confirm that unrelated local files are not present.

Review for accidental disclosure of:

```text
Passwords
Private SSH keys
Access credentials
Environment files
Terraform state
Private certificates
Local secret configuration
```

If unexpected files appear, correct the feature branch before merging.

---

# 22. Merge the Pull Request

For a small documentation branch, **Squash and merge** is a clean approach because it keeps the change represented as a single commit on `main`.

After review:

```text
Pull Request
    |
    v
Squash and merge
    |
    v
main
```

After the merge completes, the remote feature branch can be deleted.

---

# 23. Update the Local `main` Branch

The remote `main` now contains the merged documentation, but the local `main` must be updated.

Switch to `main`:

```bash
git switch main
```

Pull the latest changes:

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

Verify the documentation:

```bash
ls -lh docs/GIT_INSTALLATION_MACOS.md
```

Check recent history:

```bash
git log --oneline --decorate -5
```

---

# 24. Delete the Local Development Branch

After the Pull Request has been merged and local `main` has been updated:

```bash
git branch -d git-install-dev
```

Verify:

```bash
git branch
```

Expected:

```text
* main
```

If the remote branch was deleted through GitHub, remove stale remote references locally:

```bash
git fetch --prune
```

---

# 25. Final Repository State

The final repository should resemble:

```text
create-vm-by-terraform/
├── README.md
└── docs/
    └── GIT_INSTALLATION_MACOS.md
```

The final branch state should be:

```text
Local:
  main

Remote:
  main
```

The temporary development branch has completed its purpose and can be removed.

---

# 26. Daily Git Workflow After Initial Setup

After the first-time configuration is complete, a normal change should follow this pattern.

Start from `main`:

```bash
git switch main
git pull
```

Create a new branch:

```bash
git switch -c <new-branch-name>
```

Make the required changes.

Review:

```bash
git status
git diff
```

Stage only intended files:

```bash
git add <file>
```

Review staged content:

```bash
git diff --cached
```

Commit:

```bash
git commit -m "<clear-commit-message>"
```

Push:

```bash
git push -u origin <new-branch-name>
```

Then:

```text
Create Pull Request
Review
Merge
Update local main
Delete completed branch
```

Avoid making normal project changes directly on `main`.

---

# 27. Essential Safety Rules

Use these rules for every repository.

## Never commit sensitive local data

Keep the following outside Git:

```text
Private SSH keys
Passwords
Cloud credentials
Access credentials
Secret environment files
Terraform state
Private certificates
Machine-specific secret configuration
```

## Review before committing

Use:

```bash
git status
git diff
git diff --cached
```

## Review before pushing

Use:

```bash
git log --oneline --decorate -5
git status
```

## Use `.gitignore`

For an Infrastructure as Code repository, create a `.gitignore` before adding Terraform state or local variable files.

A Terraform-oriented example is:

```gitignore
# Terraform working directory
.terraform/

# Terraform state
*.tfstate
*.tfstate.*

# Local variable files
*.tfvars
*.tfvars.json

# Plans
*.tfplan

# Environment files
.env
.env.*

# Private keys and certificates
*.pem
*.key
*.p12
*.pfx

# macOS
.DS_Store

# Keep example configuration files
!terraform.tfvars.example
```

The example configuration file should contain only safe placeholder values.

---

# 28. Troubleshooting Reference

## `git branch` shows nothing

Check:

```bash
git branch --show-current
git status
```

If the repository has no commits yet, create the initial commit.

---

## Repository is still on `master`

Run:

```bash
git branch -M main
```

For future repositories:

```bash
git config --global init.defaultBranch main
```

---

## `origin already exists`

Check:

```bash
git remote -v
```

If the URL is wrong:

```bash
git remote set-url origin <correct-repository-url>
```

If you want to completely remove it:

```bash
git remote remove origin
```

---

## Verify there is no remote

Run:

```bash
git remote -v
```

No output means no remote is configured.

---

## Wrong file was staged

To remove a file from the staging area without deleting the local file:

```bash
git restore --staged <file>
```

Check:

```bash
git status
```

---

## Need to discard an unstaged file modification

Only if the local change is definitely not needed:

```bash
git restore <file>
```

This discards the unstaged modification, so inspect the file first.

---

## Push reports that no upstream exists

For a new branch:

```bash
git push -u origin <branch-name>
```

After that:

```bash
git push
```

is sufficient.

---

# 29. Validation Checklist

Before considering the initial Git setup complete, verify:

```bash
git --version
git config --global --get init.defaultBranch
git branch --show-current
git status
git remote -v
git log --oneline --decorate -5
```

A successfully completed workflow should have:

```text
Git installed
Default branch configured as main
Local main branch present
Remote origin configured
Initial main branch pushed
Documentation merged through a Pull Request
Local main synchronized with remote main
Temporary development branch removed
Working tree clean
```

---

# 30. Tested Configuration

This procedure was tested with:

```text
Hardware:         Apple Mac M5 Pro
Operating System: macOS Tahoe 26.6.1
Architecture:     Apple Silicon
Shell:            bash
Git Version:      2.55.0
```
The installed Git version may differ when this guide is used later.

---

## Document Information

```text
File:    docs/git_install_on_mac_os.md
Project: create-vm-by-terraform
Purpose: Git installation and first-time GitHub workflow on macOS
```

Keep this document updated whenever the repository's Git workflow changes.
