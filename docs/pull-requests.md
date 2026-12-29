\# Pull Requests in GitHub



\## 1. Introduction



A pull request (PR) is a feature on GitHub that allows developers to propose changes to a project. It helps team members review code, discuss improvements, and check changes before merging them into the main branch.



\## 2. What Is a Pull Request?



A pull request is a request to integrate changes from one branch into another branch. For example, a developer can create a feature branch, make changes, push the branch to GitHub, and open a pull request to request that the changes be merged into `main`.



\## 3. Steps for Creating a Pull Request



1\. Create a feature branch.

2\. Make changes to project files.

3\. Stage and commit the changes.

4\. Push the branch to GitHub.

5\. Open the repository on GitHub.

6\. Select Pull requests and click New pull request.

7\. Choose the base branch (`main`) and the compare branch.

8\. Add a clear title and description.

9\. Submit the pull request for review.



\## 4. Important Git Commands



\- `git switch -c feature/example`: Creates and switches to a new branch.

\- `git add .`: Stages changes.

\- `git commit -m "Add new feature"`: Saves changes in a commit.

\- `git push -u origin feature/example`: Uploads the branch to GitHub.

\- `git pull origin main`: Downloads and integrates updates from the remote main branch.



\## 5. Practical Example



```bash

git switch -c feature/new-page

git add docs/new-page.md

git commit -m "Add new documentation page"

git push -u origin feature/new-page

```



After pushing, open GitHub and create a pull request from `feature/new-page` into `main`.



\## 6. Code Review and Approval



Team members can review a pull request by reading the changes, leaving comments, and suggesting improvements. The author can make corrections and push additional commits. Once the required reviews are completed, an authorized maintainer can merge the pull request.



\## 7. Benefits of Pull Requests



\- Improve collaboration among developers.

\- Help identify mistakes before merging.

\- Encourage discussion and knowledge sharing.

\- Keep the main branch organized.

\- Provide a record of project changes and reviews.



\## 8. Conclusion



Pull requests are an important part of collaborative software development. They make it easier for developers to review, discuss, and integrate changes safely into shared projects.



\## References



\- GitHub Documentation: https://docs.github.com/en/pull-requests

\- Git Documentation: https://git-scm.com/docs

## 9. What Happens After a Pull Request Is Merged?

After a pull request is approved and merged, its changes become part of the target branch, usually `main`. Team members should update their local main branch using `git pull origin main`. Once the work is safely merged, the feature branch can be deleted to keep the repository organized.
