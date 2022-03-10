## Required Installations:

* [Python3](https://www.python.org/downloads/windows/)

     *Don't forget to update your PATH!*

* [Code Editor: VS Code](https://code.visualstudio.com/)

* Install Django

Write below command to cmd!

     pip install Django==3.2.10

* [PythonAnywhere API token](www.pythonanywhere.com)

     *Create an account*

     *Account>API Token>Create a new API token*


## Start Project

**1) First of all, create new file by using cmd! It is important that special characters should not be in your path!**

Go to the directory that you will create your project!

    `cd C:\Users\kogla\Documents`

Create your new directory!

    `mkdir swe573`

Go to new directory!

    `cd swe573`

**2) Establish Virtual Environment**

Crete your virtual environment inside your project directory!

    `python -m venv myvenv`

![image](https://user-images.githubusercontent.com/24697147/157713834-3de4b2eb-3ce2-4d6f-8305-305714f01860.png)

**3) Push the project to github**

Create new Git Repository! Check for more information: [Git Version Control System](https://github.com/koglak/SWE573/wiki/Git-Version-Control-System)

You should see git directory in your project directory!

     `git init`

![image](https://user-images.githubusercontent.com/24697147/157714532-a0b37d33-27a8-4c0b-914a-51f9d74dfe0a.png)

Add your all files to stage

    `git add .`

Make your first commit!   

    `git commit -m "Initial commit"`

**A remote repository** in Git, also called a remote, is a Git repository that’s hosted on the Internet or another network, such as Github.

The `git remote` command lets you create, view, and delete connections to other repositories. Below code creates a connection with your github repository.

    `git remote add origin https://github.com/koglak/SWE573.git`

![image](https://user-images.githubusercontent.com/24697147/157715648-5d6bca0b-a685-4d5e-bf10-d7a884b2ef41.png)

The `git push` command is used to write to a remote repository. "origin" is a shorthand name for the remote repository that a project was originally cloned from. More precisely, it is used instead of that original repository's URL. In other words, The term "git origin master" is used in the context of a remote repository.

    `git push -u origin master`

      