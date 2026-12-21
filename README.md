# Git And Github Setup:

# Git --> Offline Work(Work with Local System) --> ex. pdf into mobile
# Github --> Online Work(Work with Cloud) --> ex. pdf into ggogle drive

1. Git Setup:
<br>
--> Download git:(one time setup)
<br>
--> open git bash and run below command
<br>
git config --global user.name "Your Name"
<br>
git config --global user.email "you@example.com"
<br>

2. Upload project on Github:
<br>
--> create a repo into github (readme.md --> off)
<br>
--> copy the command
<br>
git add origin <link> (link local project to github)
<br>
--> open terminal and run the below code
<br>
git init (add git folder into project folder)
<br>
git and origin <link> (paste copy command)
<br>
git add . (add all files and folder to github)
<br>
git commit -m "msg" (give a msg with uploaded files and folder)
<br>
git push origin <branch name> (push code to github)


Task:
<br>
    1.Delete Assests folder
    <br>
    2. Delete App.css
    <br>
    3. Modify App.jsx (write --> welcome to homepage)
    <br>
    4. remove All css into index.css
    <br>
    5. Add into github
    <br>
(git add ., git commit -m "complete task", git push origin main)