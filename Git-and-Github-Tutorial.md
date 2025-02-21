# Git & GitHub Quick Tutorial

## 1. Requirements
Ensure you have the following installed:
- [Git](https://git-scm.com/downloads)
- A [GitHub](https://github.com) account
- Terminal or Git Bash

## 2. Setting Up
Configure Git with your identity:
```sh
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```
Check your configuration:
```sh
git config --list
```
Generate and add an SSH key (optional but recommended):
```sh
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
cat ~/.ssh/id_rsa.pub
```
Add the key to your [GitHub SSH settings](https://github.com/settings/keys).

## 3. Create Your Own Project
Initialize a new repository:
```sh
mkdir my-project && cd my-project
git init
```
Add a remote repository:
```sh
git remote add origin git@github.com:your-username/my-project.git
```
Create a file, add, commit, and push:
```sh
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

## 4. Work on Existing Repositories
Clone a repository:
```sh
git clone git@github.com:username/repository.git
cd repository
```
Create a new branch and switch to it:
```sh
git checkout -b feature-branch
```
Make changes, commit, and push:
```sh
git add .
git commit -m "Describe changes"
git push origin feature-branch
```
Create a Pull Request on GitHub.

## 5. Advanced Usage
### Multiple Remote Repositories
You can work with multiple remotes, for example, a personal GitHub repository and a team repository on Bitbucket.

Add multiple remotes:
```sh
git remote add github git@github.com:your-username/my-project.git
git remote add bitbucket git@bitbucket.org:team-name/my-project.git
```
Push to GitHub:
```sh
git push github main
```
Push to Bitbucket:
```sh
git push bitbucket main
```
Push to both repository:
```sh
git push --all
```
Fetch from both remotes:
```sh
git fetch --all
```
Set a default remote for pushing:
```sh
git remote set-url --push origin git@github.com:your-username/my-project.git
```

### Rebasing
Synchronize with the latest main branch:
```sh
git checkout main
git pull origin main
git checkout feature-branch
git rebase main
```
### Stashing Changes
Temporarily save changes:
```sh
git stash
```
Apply stashed changes:
```sh
git stash pop
```
### Undoing Changes
Reset last commit (keep changes):
```sh
git reset --soft HEAD~1
```
Discard all local changes:
```sh
git reset --hard HEAD
```
### Tagging Versions
Create and push a tag:
```sh
git tag -a v1.0 -m "Version 1.0"
git push origin v1.0
```

---

