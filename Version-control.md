# What do we use for version control
For this project we use Github as version control for our Unity project.

## Rules
The rules below are there to make sure everyone knows what is allowed and how you need to use Github.

### develop
This is our main branch. This branch is holy. It is `NOT ALLOWED` to work om this branch. This way the develop always has a playable project. If you want to merge your branch you need to create a pull request. 

### Branch names
In this project we use the `feature/` and `hotfix/` branch names. When we create a mechanic or import art the branch will start with feature/(name of the branch). When we need to fix a small issue we'll create a branch called hotfix/(name branch). 

### Feature branch
When we want to develop a mechanic or import assets we follow the version control rules. Our branch names start with `feature/` followed by the branch title. for example feature/creating-state-machine. You need to make a pull request to merge this branch with the develop.

### Hotfix
For small changes we use `hotfix/` branches. These branches are allowed to be merge with develop without a pull request. If develop breaks because of this we will need to fix develop as soon as possible.

### pull requests
Because the develop is holy you need to make a pull request. When we create a pull request we'll select the right branch and ask reviewers to review your code, art or anything you changed. If one person reviewed it they can give permission to merge the branch with develop. 

NOTE: We will merge develop to our own feature branches as much as possible. This way our branches will be staying up to date and will be causing less merging issues.

