
# 1. Git Version Control System

## 1.1. What is Git?

**Git** is a widely used version control system. It is open source and free system. Famous creator of Linux operating system, Linus Torvalds, had created git in 2005. Enormous number of projects are based on git, including commercial and open source projects. Moreover, git is compatible with many operating system, as well as, IDEs. This is why, git is large-scale preferred system. In addition that, performance of git is high when it is compared to other alternatives [<sup>[1]</sup>](#1).

Git repositories include all files of preject and revision history. Therefore, it is used to track changes in the code[<sup>[2]</sup>](#2).

* Helps to save history of project,
* Allows to work on same project collobratively, 
* Allows to use it offline,
* Allows to track changes in source code,
* Supports non-linear development
* Provides ease-of-use for branching.

![Git Version Control](https://www.simplilearn.com/ice9/free_resources_article_thumb/business-org.JPG)

## 1.2. What is Branching?

Branching is a feature in git. Before edition in code is not ready, git creates a branch which is apart from master branch. After developer committed the edition, git merges master branch and editted branch together[<sup>[3]</sup>](#3).
 

![Branching](https://wac-cdn.atlassian.com/dam/jcr:a905ddfd-973a-452a-a4ae-f1dd65430027/01%20Git%20branch.svg?cdnVersion=240)

## 1.3. Git Commands [<sup>[4]</sup>](#4)

Here is the mostly used git commands as cheat sheet.

### 1.3.1. Setup

The <em>git config</em> command sets configuration values for your Git installation. <em>git config</em> directly writes to local level by default without configuration option. <em>--local</em> config values are stored in repo's .git directory. <em>--global</em> config values are stored in the user's home directory. <em>--system</em> config values are applied to entire machine, which covers all users on an OS and all repos[<sup>[5]</sup>](#5).


| Command | Description |
| --- | --- |
| `git config --global user.name “[firstname lastname]”` | Set a name to identify person|
| `git config --global user.email “[valid-email]”` | Set a e-mail address to associate with person |

### 1.3.2. Setup & Init

<em>git init</em> command creates new Git repository, as well as, converts an existing project to git repository. This is usually first command to run. It initialize git configuration under .git sub-directory file. *git clone* is depended on *git init* command. Because, *git clone* is used to copy/clone an existing repo at in a new directory, at another location[<sup>[6]</sup>](#6).

| Command | Description |
| --- | --- |
| `git init` | creates new directory as a Git repository |
| `git init <directory>` | initialize an existing directory as a Git repository |
| `git clone [url]` | Revoke all repository from a hosted location via URL |

### 1.3.3. Stage & Snapshot

*git diff* command shows the differences between files in two commits or between a commit and your current repository. Before *git commit*, files which will be committed should be determined for git system. In this case, *git add* command is used to put those files in stage area. Later on, *git commit* is used to capture the state of project. If a file accidently is staged, *git reset* is used to unstage that file. *git status* is used to display state of repo and staging area.  Therefore, you can see the tracked, untracked files and changes. The command will not display any commit records or information[<sup>[7]</sup>](#7).

| Command | Description |
| --- | --- |
| `git status` | show modified files in working directory |
| `git add [file]` | add a file for next commit (stage)|
| `git reset [file]` | unstage a file while retaining the changes in working directory |
| `git diff` | diff of what is changed but not staged |
| `git diff --staged` | diff of what is staged but not yet commited |
| `git commit -m “[descriptive message]”` | commit your staged content as a new commit snapshot |

### 1.3.4. Branch & Merge

*git branch* command allows to create, list, rename and delete branches. It does not allow to switch between branches. When a new feature is under development, new branch is created by using *git branch new_branch*. Once it is created, *git checkout new_branch* command is used to swith new branch. Mostly, *git merge* is used to combine two branches[<sup>[8]</sup>](#8).


| Command | Description |
| --- | --- |
| `git branch` | list your branches |
| `git branch [branch-name]` | create a new branch at the current commit|
| `git checkout` | switch to another branch and check it out into your working director |
| `git merge [branch]` | merge the specified branch’s history into the current one |
| `git log` | show all commits in the current branch’s history |

### 1.3.5. Other Widely Used Git Commands

| Command Type | Command | Description |
| --- | --- | --- |
| Inspect & Compare | `git log` | show the commit history for the currently active branch |
| Inspect & Compare | `git log branchB..branchA` | show the commits on branchA that are not on branchB |
| Inspect & Compare | `git diff branchB...branchA` | show the diff of what is in branchA that is not in branchB |
| Track Path Changes | `git rm [file]` | delete the file from project and stage the removal for commit |
| Rewrite History | `git rebase [branch]` | apply any commits of current branch ahead of specified one |
| Rewrite History | `git reset --hard [commit]` | clear staging area, rewrite working tree from specified commit |
| Temporary Commits | `git stash` | Save modified and staged changes |
| Temporary Commits | `git stash list` | list stack-order of stashed file changes |
| Temporary Commits | `git stash pop` | write working from top of stash stack |
| Temporary Commits | `git stash drop` | discard the changes from top of stash stack |


# 2. Performing API Test

## 2.1. What is API?

**API(Application Programming Interface)** is a bridge between database and user interface. When an application has been used on mobile phone, the application has been connected to internet, therefore, it can send data to server. When server received data, it firstly interprets data, secondly takes required action and finally response to mobile phone. The application interprets the response and presents to user. These steps are happened through API. In summary, it is a connection between softwares.

*As a real life example*, when user tries to book a flight online by using Kayak, skyscanner and so on, API takes the requests, interacts with travel service to take required information from airline's database. When it received information, API shares the response with user.

**API provides security** for users, because it shared small package of data. Consequently, it became valuable for many business and major companies like Google, eBay, Amazon use it[<sup>[9]</sup>](#9).

## 2.2. What is API Testing?

API testing is kind of software testing which validates API. Main purpose of API testing is controlling the functionality, reliability, security and performance of programming interfaces. Moreover, it is intended to reveal bugs. Testing API is quite important during product development phase. API testing is a step to understand quality of software product[<sup>[10]</sup>](#10).

Types of API testing:

* Functionality
* Reliability
* Load
* Security
* Creativity
* Proficency
* Negativity

## 2.3. What is Wikidata?

**Wikidata** is a free and open database. It collects structured data and provides them to Wikipedia, Wikimedia Commons and the other wikies. You can modify, copy, distribute and perform data without permission. It is collaboratively maintained, in other words, Wikidata editors decides the rules of content creation and management. Moreover, it is multilingual, entered data in any language is directly available in all other languages[<sup>[11]</sup>](#11).

## 2.4. Performing API Test for Wikidata

[Wikidata Query Service](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial) is a tool to provide information about Wikidata's content. **SPARQL** is a language of quaries for databases. Using this language, you can ask many questions to database as query via Wikidata Query Service and service brings the results[<sup>[12]</sup>](#12).

A basic query, which is shared Wikidata:

 ```
SELECT ?a ?b ?c
WHERE
{
  x y ?a.
  m n ?b.
  ?b f ?c.
}
```

As an example which is given in Wikidata:

 ```
SELECT ?child
WHERE
{
  #  child "has parent" Bach
  ?child parent Bach.
  # (note: everything after a ‘#’ is a comment and ignored by WDQS.)
}
 ```

On Wikidata, items and properties are not identified by human-readable names like “father” (property) or “Bach” (item).  For simple WDQS triples, items should be prefixed with wd:, and properties with wdt:. To identify item or property, Q-number of them has been used.
As another example:

 ```
SELECT ?child
WHERE
{
# ?child  father   Bach
  ?child wdt:P22 wd:Q1339.
}
 ```

I wanted to filter ancient cities in Turkey where on İpekyolu. As a result of my query, 3 cities have been listed.

```
SELECT ?city
WHERE
{
  #ancient city as archeological sit
  ?city wdt:P31 wd:Q839954.
  #located in Turkey
  ?city wdt:P17 wd:Q43.
  #administrative territorial entity is İpekyolu
  ?city wdt:P131 wd:Q16848468 .
}
 ```

## REFERENCES

<a name="1"> [1] </a> [Git Tutorial](https://www.atlassian.com/git/tutorials/what-is-git#security)

<a name="2"> [2] </a> [What is Git: Features, Command and Workflow in Git](https://www.simplilearn.com/tutorials/git-tutorial/what-is-git)

<a name="3"> [3] </a> [Git Branch](https://www.atlassian.com/git/tutorials/using-branches)

<a name="4"> [4] </a> [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

<a name="5"> [5] </a> [Git Commit & Stage](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-config#:~:text=The%20git%20config%20command%20is,modify%20a%20configuration%20text%20file.)

<a name="6"> [6] </a> [Git Init](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-init#:~:text=The%20git%20init%20command%20creates,run%20in%20a%20new%20project.)

<a name="7"> [7] </a> [Stage & Commit](https://www.nobledesktop.com/learn/git/stage-commit-files)

<a name="8"> [8] </a> [Branch & Merge](https://www.atlassian.com/git/tutorials/using-branches/git-merge)

<a name="9"> [9] </a> [What is an API?](https://www.mulesoft.com/resources/api/what-is-an-api)

<a name="10"> [10] </a> [API Testing 101: Learn The Basics](https://www.soapui.org/learn/functional-testing/api-testing-101/)

<a name="11"> [11] </a> [Wikidata Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction)

<a name="12"> [12] </a> [Wikidata:SPARQL tutorial](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial)