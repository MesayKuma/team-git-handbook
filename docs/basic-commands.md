\- What Git is.

\- What GitHub is.

\- git init

\- git status

\- git add

\- git commit

\- git log

\- git push and git pull


Basic Git Commands



1.Introduction



Git is a distributed version control system used to track changes in files and coordinate work among developers. GitHub is an online platform that hosts Git repositories and supports collaboration.



2\. Important Git Commands



1.git init



Creates a new Git repository in the current folder.



```bash

git init

```



2.git status



Shows the current state of the working directory and staged changes.



```bash

git status

```



3.git add



Adds modified or new files to the staging area.



```bash

git add docs/basic-commands.md

```



4.git commit



Saves staged changes as a commit in the repository history.



```bash

git commit -m "Add basic commands page"

```



5.git log



Displays the history of commits.



```bash

git log --oneline

```



6.git branch



Lists the local branches.



```bash

git branch

```



7.git switch



Switches to another branch or creates a new branch.



```bash

git switch main

```



8.git push



Uploads local commits to a remote repository.



```bash

git push origin main

```



9.git pull



Downloads and integrates changes from a remote repository.



```bash

git pull origin main

```



10.git clone



Copies a remote repository to a local computer.



```bash

git clone https://github.com/MesayKuma/team-git-handbook.git

```



3.Practical Example



A contributor can use the following commands to save and upload changes:



```bash

git status

git add docs/basic-commands.md

git commit -m "Add basic Git commands page"

git push origin feature/basic-commands

```



4.Conclusion



Git commands help developers track changes, organize their work, collaborate with team members, and maintain project history. Understanding these commands is essential for effective software development.

"Using Git regularly helps teams work together while keeping a clear record of project changes."

References



\- Git Documentation: https://git-scm.com/docs

\- GitHub Documentation: https://docs.github.com/






