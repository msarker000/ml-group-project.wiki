Here is how to use git this project

Let say, You are assigned a issue-7: Create visualization for dataset.

Here is the step by step approach


1. Clone git repository. (git clone ...)
2. Create a branch (git checkout -b review/issue-7)
3. Create notebooks or script file you may need. Note that if it is independent work then add your file in root 
directory. example issue-7 is assigned to one person so it is individual. we can create a notebook in the root directory of the project. let say you doing a part of preprocessing, Since editing a notebook by multiple user is difficult so we can add a notebook in experimentals folder. then we done we can share and take those code and add on final prepocessing file.

4. Add your file in (git add file-name)
5. Commit your change. (git commit -m 'issue-7: Create visualization for dataset'
6. Push your changes(git push origin review/issue-7)
7. Create a pull request from github and assign reviewer
8. Reviewer will comments on the pull request
9. Developer will change according to reviewer if needed otherwise merge pull request to master branch



 

