# Required Installations:

* [Python3](https://www.python.org/downloads/windows/)

     *Don't forget to update your PATH!*

* [Code Editor: VS Code](https://code.visualstudio.com/)

* Install Django

Write below command to cmd!

     pip install Django==3.2.10

* [PythonAnywhere API token](www.pythonanywhere.com)

     *Create an account*

     *Account>API Token>Create a new API token*


# Start Project

## 1) First of all, create new file by using cmd! It is important that special characters should not be in your path!

Go to the directory that you will create your project!

    cd C:\Users\kogla\Documents

Create your new directory!

    mkdir swe573

Go to new directory!

    cd swe573

## 2) Establish Virtual Environment

Crete your virtual environment inside your project directory!

    `python -m venv myvenv`

![image](https://user-images.githubusercontent.com/24697147/157713834-3de4b2eb-3ce2-4d6f-8305-305714f01860.png)

## 3) Install Django!

Create a new `requirements.txt` file in your project directory!

Put below lines inside requirements.txt and save it!

    Django~=3.2.10

Write below line in your cmd and install Django!

    pip install -r requirements.txt

## 4) Activate your virtual environment!

    myvenv\Scripts\activate

## 5) Create your new Django Project!

    django-admin.exe startproject mysite .

![image](https://user-images.githubusercontent.com/24697147/157759259-1c445166-3449-4d13-b2dd-02dab08b47f0.png)

## 6) Go to your setting.py file and add & update below lines.

     LANGUAGE_CODE = 'tr-TR'

     STATIC_URL = '/static/'
     STATIC_ROOT = BASE_DIR / 'static'

     ALLOWED_HOSTS = ['127.0.0.1', '.pythonanywhere.com']

## 7) Create a database!

     python manage.py migrate

## 8) Start web-service!

     python manage.py runserver

## 9) Your website is ready!

Copy the localhost address and paste to your web browser!

## 10) How to stop web service?

If you click Ctrl+C in your terminal, you can stop service.

## 11) How to deactivate virtual environment? 

Write below comment to your terminal!

     deactivate 

# Push the project to Github

Create new Git Repository! Check for more information: [Git Version Control System](https://github.com/koglak/SWE573/wiki/Git-Version-Control-System)

## 1) You should see git directory in your project directory!

     git init

![image](https://user-images.githubusercontent.com/24697147/157714532-a0b37d33-27a8-4c0b-914a-51f9d74dfe0a.png)

## 2) Add your all files to stage

    git add .

## 3) Make your first commit!   

    git commit -m "Initial commit"

## 4) Connect local project with your Github repository!

**A remote repository** in Git, also called a remote, is a Git repository that’s hosted on the Internet or another network, such as Github.

The `git remote` command lets you create, view, and delete connections to other repositories. Below code creates a connection with your github repository.

    git remote add origin https://github.com/koglak/SWE573.git

![image](https://user-images.githubusercontent.com/24697147/157715648-5d6bca0b-a685-4d5e-bf10-d7a884b2ef41.png)

## 5) Push your local project to Github!

The `git push` command is used to write to a remote repository. "origin" is a shorthand name for the remote repository that a project was originally cloned from. More precisely, it is used instead of that original repository's URL. In other words, The term "git origin master" is used in the context of a remote repository.

    git pull origin master --allow-unrelated-histories

GitHub is working on replacing the term "master" on its service with a neutral term like "main" to avoid any unnecessary references to slavery.

    git push -u origin main

Now all the files should be visible in github! 🥳 

![image](https://user-images.githubusercontent.com/24697147/157758947-e4f78887-c46f-4c35-9949-4126371c0435.png)

      