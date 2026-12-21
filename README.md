# Git And Github Setup:

# Git --> Offline Work(Work with Local System) --> ex. pdf into mobile
# Github --> Online Work(Work with Cloud) --> ex. pdf into ggogle drive

1. Git Setup:
--> Download git:(one time setup)
--> open git bash and run below command
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

2. Upload project on Github:
--> create a repo into github (readme.md --> off)
--> copy the command
git add origin <link> (link local project to github)
--> open terminal and run the below code
git init (add git folder into project folder)
git and origin <link> (paste copy command)
git add . (add all files and folder to github)
git commit -m "msg" (give a msg with uploaded files and folder)
git push origin <branch name> (push code to github)