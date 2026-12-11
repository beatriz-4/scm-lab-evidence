Q1: Why is a commit history useful when maintaining software?
Because it records the changes made to a project including what and when it changed. This records help developer to track previous change nd identify when a bug has been introduced. For example, if the README file suddenly contains incorrect information, a developer can check the commit history to find which commit changed the file. In my scm-lab-evidence repository, I made commits such as "Add student name to README" and "Add .gitignore". These records help me identify which changes were made in each commit.

Q2: Explain the difference between Git and GitHub, using your two repositories (the exercise
repository and scm-lab-evidence) as examples.
Git is a version control system that runs on my computer. It allows me to track changes, create commits and manage different versions of my project.

GitHub is an online platform that hosts Git repositories. It allows developers to store their repositories online and collaborate with others.

For example, I used Git to manage commits in my local scm-lab-evidence repository. I then used GitHub to upload and store the repository online. Similarly, the GitHub Skills exercise repository allowed me to practise using branches and pull requests through GitHub.

Q3: In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing
main directly. What risk does this reduce?
Reduces the risk of introducing errors or incomplete changes directly into the main branch. It allows other developers to review the changes before they are merged into main. This helps maintain the stability and quality of the main branch.

Q4: State which of your commands changed only your computer and which changed GitHub.
Commands that changed only my computer:
git init – created a local Git repository.
git add – added files to the staging area.
git commit – saved changes in the local repository.
git switch -c – created and switched to a new branch.
git restore – discarded unstaged changes.
mkdir – created a folder.
git clone – downloaded a copy of the repository to my computer.

Commands that changed GitHub:
git push – uploaded local commits to GitHub.

The git remote add origin command only configured the connection between my local repository and GitHub. It did not upload any files or commit


Concept table Part 1

Term: Definition (in sentence)

Repository: Where your projects files and version history reside. 
Working tree (working directory): Where you work on the file like create, modify or delete files before staging and commit. 
Staging area (index): Contain the selected changes that you want to commit.
Commit: Record the commited snapshot of the file’s changes with author and date.
Branch: It is a development line, a moveable pointer to a line of commits that allows you to work on changes independently without affecting other branches.
Merge: Combine all changes of files from different branches.
Remote: A copy of repository on another server or online. 
Pull: Retrieve changes from remote repository and update the local repository 
Push: Upload the commited changes from local repository to the remote repository.
Clone: Create a copy of existing remote reposiroty into your local repo.
