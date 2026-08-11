# Git and GitHub Error–Solution Guide

## Purpose

This document is a practical troubleshooting reference for common Git and GitHub problems during first-time repository setup, branch creation, remote configuration, pushing, Pull Request creation, and merging.

It is written for beginners but follows a production-style Git workflow. All examples use placeholders and avoid real usernames, email addresses, tokens, passwords, private keys, or private workstation paths.

----
## 1. Git Is Not Installed

### Symptom

```text
zsh: command not found: git
```

### Cause

Git is not installed or is not available in your shell `PATH`.

### Solution

Check first:

```bash
git --version
```

If Git is unavailable, install it using Homebrew:

```bash
brew update
brew install git
```

Verify:

```bash
git --version
which git
```

Alternative: install Apple Command Line Tools:

```bash
xcode-select --install
```

Then verify again:

```bash
git --version
```

---

## 2. Git Email Was Configured Incorrectly

### Symptom

Your Git configuration contains formatted text such as:

```text
[email@example.com](mailto:email@example.com)
```

instead of a plain email address.

### Cause

Markdown-formatted text was copied into the terminal.

### Solution

Correct the value:

```bash
git config --global user.email "YOUR_EMAIL_ADDRESS"
```

Verify:

```bash
git config --global --get user.email
```

Expected format:

```text
name@example.com
```

### Prevention

Always use plain text values in Git commands.

---

## 3. `git branch` Shows Nothing

### Symptom

After:

```bash
git init
```

this command:

```bash
git branch
```

shows no branches.

### Cause

The repository has no commit yet.

### Diagnosis

Run:

```bash
git branch --show-current
git status
```

If Git reports:

```text
main
```

and:

```text
No commits yet
```

the repository is working normally.

### Solution

Create the first commit:

```bash
echo "# Project" > README.md
git add README.md
git commit -m "chore: initialize repository"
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

## 4. `git switch <branch>` Returns `invalid reference`

### Symptom

```text
fatal: invalid reference: git-install-dev
```

### Cause

The branch does not exist yet.

### Solution

Create and switch to the branch:

```bash
git switch -c git-install-dev
```

Verify:

```bash
git branch --show-current
```

Expected:

```text
git-install-dev
```

---

## 5. Repository Has No Commits Yet

### Symptom

```text
No commits yet
```

### Why It Matters

A clean Pull Request workflow needs a real base branch, usually `main`.

### Recommended Fix

Create a base commit on `main` first:

```bash
git branch -M main
echo "# Project" > README.md
git add README.md
git commit -m "chore: initialize repository"
```

Then create the feature branch:

```bash
git switch -c git-install-dev
```

---

## 6. `origin already exists`

### Symptom

```text
error: remote origin already exists.
```

### Cause

A remote named `origin` is already configured.

### Diagnosis

```bash
git remote -v
```

### Solution A — Correct the Existing URL

```bash
git remote set-url origin <correct-repository-url>
```

### Solution B — Remove and Recreate `origin`

```bash
git remote remove origin
git remote add origin <repository-url>
```

Verify:

```bash
git remote -v
```

---

## 7. Wrong Remote URL

### Symptom

Pushes go to the wrong repository, or Git reports that the repository cannot be found.

### Diagnosis

```bash
git remote -v
```

### Correct SSH Format

```text
git@github.com:<account-name>/<repository-name>.git
```

### Correct HTTPS Format

```text
https://github.com/<account-name>/<repository-name>.git
```

### Solution

```bash
git remote set-url origin <correct-repository-url>
```

Verify:

```bash
git remote -v
```

### Common Mistake

Do not paste formatted Markdown like:

```text
[git@github.com](mailto:git@github.com):...
```

Use the plain Git URL only.

---

## 8. How to Unlink a Remote Repository

### Requirement

Remove the remote connection without deleting local files, branches, or commits.

### Solution

```bash
git remote remove origin
```

Verify:

```bash
git remote -v
```

No output means the remote was removed.

To reconnect later:

```bash
git remote add origin <repository-url>
```

---

## 9. `Repository not found`

### Symptom

```text
ERROR: Repository not found.
fatal: Could not read from remote repository.
```

### Common Causes

- The remote repository does not exist.
- The repository name is wrong.
- The account or organization name is wrong.
- The authenticated account lacks access.
- The remote URL is incorrect.

### Diagnosis

```bash
git remote -v
```

For SSH:

```bash
ssh -T git@github.com
```

Check that the repository exists and that the authenticated account can access it.

### Fix

```bash
git remote set-url origin <correct-repository-url>
git push -u origin main
```

---

## 10. Permission Denied or No Permission to Push

### Symptom

You see a message such as:

```text
You don't have permissions to push to this repository.
```

### Cause

The authenticated GitHub account does not have write access, or the wrong SSH key/account is being used.

### Do Not

Do not create a fork if the repository is supposed to be your own repository.

### Diagnosis

```bash
ssh -T git@github.com
git remote -v
```

The authenticated account must have push permission to the target repository.

---

## 11. SSH Authentication Problems

### Symptom

```text
Permission denied (publickey).
```

### Diagnosis

Check SSH files:

```bash
ls -la ~/.ssh
```

Check loaded keys:

```bash
ssh-add -l
```

Test GitHub:

```bash
ssh -T git@github.com
```

### Load an Existing Ed25519 Key

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

### Create a New Key

```bash
ssh-keygen -t ed25519 -C "YOUR_EMAIL_ADDRESS"
```

Load it:

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add only the `.pub` key to GitHub.

Never share:

```text
~/.ssh/id_ed25519
```

That is the private key.

---

## 12. Remote Repository Does Not Exist Yet

### Symptom

The local project exists, but `git push` fails because the GitHub repository has not been created.

### Solution

Create an empty GitHub repository first.

Recommended initial remote state:

```text
Repository name: <project-name>
README:          not initialized remotely
.gitignore:      not initialized remotely
License:         not initialized remotely
```

Then:

```bash
git remote add origin <repository-url>
git remote -v
git push -u origin main
```

---

## 13. Push the Entire Project Folder Safely

### Requirement

Push all safe project files from the VS Code terminal.

### Important

Create `.gitignore` first.

For Terraform projects:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan

.env
.env.*

*.pem
*.key
*.p12
*.pfx

.DS_Store

!terraform.tfvars.example
```

Then:

```bash
git status
git add .
git status
git diff --cached
git commit -m "chore: add project files"
git push
```

Always review staged files before committing.

---

## 14. Feature Branch Was Created Incorrectly

### Symptom

The feature branch exists but does not share history with `main`.

### Cause

The feature branch was initialized independently instead of being created from `main`.

### Correct Method

Always start with:

```bash
git switch main
git pull origin main
git switch -c <feature-branch>
```

---

## 15. `There isn't anything to compare`

### Symptom

GitHub displays:

```text
There isn't anything to compare.
```

### Possible Causes

- `base` and `compare` are the same branch.
- The branches have unrelated histories.
- The feature branch contains no commits that are not already in `main`.

### Diagnosis

```bash
git fetch origin
git merge-base origin/main origin/<feature-branch>
git log --oneline origin/main..origin/<feature-branch>
```

Expected:

- `git merge-base` returns a commit hash.
- `git log origin/main..origin/<feature-branch>` shows feature commits.

---

## 16. `main` and Feature Branch Have Entirely Different Commit Histories

### Symptom

GitHub reports:

```text
main and git-install-dev are entirely different commit histories.
```

### Cause

The feature branch was created from an unrelated root commit instead of from `main`.

### Recommended Safe Recovery

Preserve the old branch:

```bash
git switch git-install-dev
git branch backup-git-install-dev
```

Switch to `main`:

```bash
git switch main
git pull origin main
```

Delete the incorrect local feature branch:

```bash
git branch -D git-install-dev
```

Delete the incorrect remote branch:

```bash
git push origin --delete git-install-dev
```

Create the branch correctly from `main`:

```bash
git switch -c git-install-dev
```

Restore only the required file from the backup branch:

```bash
git restore --source backup-git-install-dev -- <required-file>
```

Stage and commit:

```bash
git add <required-file>
git commit -m "docs: add required documentation"
```

Verify common history:

```bash
git merge-base main git-install-dev
```

This must return a commit hash.

Push:

```bash
git push -u origin git-install-dev
```

### Avoid

For a small feature branch, do not casually use:

```bash
git merge --allow-unrelated-histories
```

That combines independent histories and can create unnecessary complexity.

---

## 17. GitHub Compare Page Shows `base: main` and `compare: main`

### Symptom

The Compare page shows:

```text
base: main
compare: main
```

and **Create pull request** is disabled.

### Cause

GitHub is comparing `main` to itself.

### Solution

Keep:

```text
base: main
```

Change the compare dropdown to:

```text
compare: <feature-branch>
```

Example:

```text
base: main
compare: git-install-dev
```

GitHub should then display the feature branch changes.

---

## 18. Create Pull Request Button Is Disabled

### Possible Causes

- `base` and `compare` are the same branch.
- No branch differences exist.
- Branch histories are unrelated.
- The feature branch has not been pushed.

### Diagnosis

```bash
git branch -a
git log --oneline origin/main..origin/<feature-branch>
```

Confirm the remote feature branch exists:

```text
remotes/origin/<feature-branch>
```

---

## 19. Merge Button Is Not Visible

### Symptom

You expect a merge button but cannot find one.

### Most Common Cause

You are still on the **Compare changes** page, not on an actual Pull Request.

### Correct Workflow

```text
Pull requests
    ↓
New pull request
    ↓
base: main
compare: <feature-branch>
    ↓
Create pull request
    ↓
Enter title and description
    ↓
Create pull request
    ↓
Actual Pull Request page
    ↓
Merge controls
```

If the page still says:

```text
Comparing changes
```

the Pull Request has not been created yet.

---

## 20. Merge Button Is Disabled

### Common Causes

- Required review is missing.
- Required checks are pending or failing.
- Branch protection blocks the merge.
- The branch is out of date.
- Merge conflicts exist.
- The Pull Request is still a draft.

### Diagnosis

If GitHub CLI is installed:

```bash
gh pr status
gh pr checks
```

If the PR is a draft:

```bash
gh pr ready
```

Also read the message directly above the disabled merge button. GitHub normally shows the blocking reason.

---

## 21. Merge Conflicts

### Symptom

GitHub reports that the branch cannot merge automatically.

### Solution

Update the feature branch with the latest `main`:

```bash
git switch <feature-branch>
git fetch origin
git merge origin/main
```

Check:

```bash
git status
```

Conflicting files can contain:

```text
<<<<<<< HEAD
feature branch content
=======
main branch content
>>>>>>> origin/main
```

Edit the file, keep the correct content, and remove conflict markers.

Then:

```bash
git add <resolved-file>
git commit -m "chore: resolve merge conflict with main"
git push
```

---

## 22. Push Reports No Upstream Branch

### Symptom

Git says the current branch has no upstream.

### Solution

For the first push:

```bash
git push -u origin <branch-name>
```

After that:

```bash
git push
```

is enough.

---

## 23. Wrong File Was Staged

### Symptom

A file appears under:

```text
Changes to be committed
```

but should not be committed.

### Solution

Unstage it without deleting the local file:

```bash
git restore --staged <file>
```

Verify:

```bash
git status
```

---

## 24. Sensitive File Was Accidentally Staged

### Examples

```text
.env
terraform.tfvars
*.tfstate
private SSH keys
cloud credentials
certificates
tokens
```

### If It Has Not Been Committed

```bash
git restore --staged <file>
```

Add the file or pattern to `.gitignore`.

### If It Was Already Committed

Treat real credentials as compromised:

1. Revoke or rotate the credential.
2. Remove it from the repository.
3. Clean Git history when necessary.
4. Verify it no longer appears in remote history.

---

## 25. Feature Branch Cleanup

After a successful merge:

```bash
git switch main
git pull origin main
git branch -d <feature-branch>
git fetch --prune
```

If the remote feature branch still exists:

```bash
git push origin --delete <feature-branch>
```

Verify:

```bash
git branch -a
```

---

## 26. Recommended First-Time Repository Workflow

Use this sequence for a brand-new project.

### Step 1 — Initialize

```bash
git init
git branch -M main
```

### Step 2 — Create the Base Commit

```bash
echo "# Project" > README.md
git add README.md
git commit -m "chore: initialize repository"
```

### Step 3 — Create the Empty Remote Repository

Create the repository in GitHub without remotely generating README, `.gitignore`, or license files.

### Step 4 — Connect the Remote

```bash
git remote add origin <repository-url>
```

### Step 5 — Push `main`

```bash
git push -u origin main
```

### Step 6 — Create the Feature Branch

```bash
git switch -c <feature-branch>
```

### Step 7 — Add the Change

```bash
git add <file>
git diff --cached
```

### Step 8 — Commit

```bash
git commit -m "<clear-message>"
```

### Step 9 — Push the Feature Branch

```bash
git push -u origin <feature-branch>
```

### Step 10 — Create the Pull Request

Use:

```text
base: main
compare: <feature-branch>
```

### Step 11 — Review and Merge

Use the repository's approved merge method.

For a small documentation change, squash merge is often appropriate.

### Step 12 — Sync Local `main`

```bash
git switch main
git pull origin main
git fetch --prune
```

---

## 27. Recommended Daily Feature-Branch Workflow

Always branch from an updated `main`:

```bash
git switch main
git pull origin main
git switch -c feature/<change-name>
```

Make changes, then:

```bash
git status
git diff
git add <file>
git diff --cached
git commit -m "<clear-commit-message>"
git push -u origin feature/<change-name>
```

Then:

```text
Create Pull Request
Review
Merge
Update local main
Delete completed feature branch
```

This prevents most branch-history and comparison problems.

---

## 28. Quick Diagnostic Commands

### Current Branch

```bash
git branch --show-current
```

### Local and Remote Branches

```bash
git branch -a
```

### Repository Status

```bash
git status
```

### Remote Configuration

```bash
git remote -v
```

### Commit Graph

```bash
git log --oneline --graph --decorate --all --max-count=20
```

### Test Common History

```bash
git merge-base origin/main origin/<feature-branch>
```

If this returns a commit hash, the branches share history.

### Show Feature Commits Not in `main`

```bash
git log --oneline origin/main..origin/<feature-branch>
```

### Show Differences

```bash
git diff origin/main...origin/<feature-branch>
```

### Verify Remote Branches

```bash
git ls-remote --heads origin
```

### Test GitHub SSH Authentication

```bash
ssh -T git@github.com
```

---

# Final Troubleshooting Decision Tree

```text
Git command fails
      |
      v
Is Git installed?
      |
      +-- No --> Install Git
      |
      +-- Yes
            |
            v
Does the local repository have a commit?
            |
            +-- No --> Create initial commit on main
            |
            +-- Yes
                  |
                  v
Does origin exist and point to the correct repository?
                  |
                  +-- No --> Add or correct origin
                  |
                  +-- Yes
                        |
                        v
Does the remote repository exist?
                        |
                        +-- No --> Create it
                        |
                        +-- Yes
                              |
                              v
Does authentication have push access?
                              |
                              +-- No --> Fix SSH/account permissions
                              |
                              +-- Yes
                                    |
                                    v
Does feature branch share history with main?
                                    |
                                    +-- No --> Recreate branch from main
                                    |
                                    +-- Yes
                                          |
                                          v
Does feature branch contain new commits?
                                          |
                                          +-- No --> Nothing to compare
                                          |
                                          +-- Yes
                                                |
                                                v
Create Pull Request
                                                |
                                                v
Is merge blocked?
                                                |
                     +--------------------------+-------------------------+
                     |                          |                         |
                 Reviews                    Checks                  Conflicts
                     |                          |                         |
                     v                          v                         v
               Get approval              Fix/wait checks          Resolve conflicts
                     \                          |                         /
                      \_________________________|________________________/
                                                |
                                                v
                                              Merge
                                                |
                                                v
                                        Pull latest main
                                                |
                                                v
                                        Delete feature branch
```

---

## Security Reminder

Never place these in repository documentation or commits:

```text
Passwords
Access tokens
Private SSH keys
Cloud secret keys
Production credentials
Private certificates
Sensitive Terraform variable files
Terraform state containing secrets
```

Use placeholders such as:

```text
<account-name>
<repository-name>
<feature-branch>
<repository-url>
<required-file>
YOUR_EMAIL_ADDRESS
```

instead of real sensitive values.

---

## Document Information

```text
File:    error-solution.md
Purpose: Git and GitHub troubleshooting reference
Scope:   Installation, branches, remotes, push, Pull Requests, and merges
```

Keep this document updated as new troubleshooting scenarios are encountered.
