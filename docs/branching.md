# Branching in Git



## 1. Introduction



Branching in Git allows developers to work on different features or changes without affecting the main project. Each branch provides an independent line of development. This makes teamwork easier and helps developers experiment safely.



## 2. Creating a Branch



To create a new branch, use:



```bash

git branch feature-name

```



To create a branch and switch to it immediately, use:



```bash

git switch -c feature-name

```



## 3. Switching Between Branches



To see all branches:



```bash

git branch

```



To switch to another branch:



```bash

git switch main

```



## 4. Merging Branches



After completing work on a branch, you can merge it into the main branch.



First, switch to main:



```bash

git switch main

```



Then merge the feature branch:



```bash

git merge feature-name

```



## 5. Benefits of Branching



- Allows team members to work independently.

- Keeps unfinished work separate from the main project.

- Makes collaboration easier.

- Helps developers test new features safely.

- Supports organized software development.



## 6. Conclusion



Branching is an important Git feature that supports teamwork and organized development. It allows developers to create, test, and combine changes without disturbing the main project.



## 7. References



- [Git Branching Documentation](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

- [Git Documentation](https://git-scm.com/doc)

The `git merge` command combines changes from one branch into the current branch. For example, after completing work on a feature branch, switch to the main branch and run `git merge feature/branching` to integrate the changes. Git may merge automatically, or it may ask you to resolve conflicts if the same lines were changed in both branches.