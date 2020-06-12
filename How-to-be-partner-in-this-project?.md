we will discuss some rules:
- suppose we have issue and want to work on it.
- the issue is developing `dialog`.

### Step 1 - Create branch
- every issue have branch at least **(important)**.
- for `dialog` issue we will create branch `feature/dialog`.
- the branch name must start with prefix `feature/`, `hotfix/` or `fixbug/` followed with name related to the issue.
- the branch name must be simple, short as possible and clear.
- if the branch name more than one word use `-` separator, for example `feature/develop-dialog`.
- all letters in lower case.

##### Create branch using Git bash
- you can install the Git-bash from [here](https://git-scm.com/downloads).
- after installation you will find this option on windows context menu.

![download](https://user-images.githubusercontent.com/16289510/84480129-be8cde00-ac9c-11ea-85b5-e81425dc9415.png)
- open `Git bash` from your repository directory
![image](https://user-images.githubusercontent.com/16289510/84480487-4f63b980-ac9d-11ea-8f38-4362042eceb6.png)
  - red rectangle (your repository directory)
  - blue rectangle (current branch name)
- go to base branch for example `master` to create new branch from it, by applying this command: 
```
git checkout master
```
- create your branch
```
git checkout -b feature/dialog
```
- automatically you will be in the new branch
##### Create branch using Visual code
- you can install visual code from [here](https://code.visualstudio.com/)
- after opening the repository directory with visual code.
- from left button corner you will see current branch

![image](https://user-images.githubusercontent.com/16289510/84484156-07479580-aca3-11ea-9ffa-6a5300b8fcc1.png)

- press on it and select base branch `master`.
- press again and select `+ Create new branch...`.
- write you branch name `feature/dialog`
- and press `Enter`.
### Step 2 - Implement the code and create commit
- write your code and be careful about changing the files.
- only work on the files related to **(complete)** your issue.
- you can commit once(recommended) when you finish your issue, or commit multiple times.
- write clear, simple and understood commits.
- all letters in lower case.

##### Create commit using Git bash
add all files, firstly
```
git add .
```
write commit
```
git commit -m"your message here"
```
you can commit multiple times, until you finish the issue.
##### Create commit using Visual code
- from this menu

![image](https://user-images.githubusercontent.com/16289510/84483642-50e3b080-aca2-11ea-935a-85df0b6f7eaa.png)
- write the commit in the input

![image](https://user-images.githubusercontent.com/16289510/84483723-72449c80-aca2-11ea-90e0-881ad59dfd72.png)
- then press 
![image](https://user-images.githubusercontent.com/16289510/84483790-88eaf380-aca2-11ea-80ab-46b4f6ea0f0e.png)

### Step 3 - Push  the work to the server
- after finish the work and commit.
- you must to push the changes to the server
##### Push using Git bash
- apply this command
```
git push
```
##### Push using Visual code
- from menu

![image](https://user-images.githubusercontent.com/16289510/84483963-c18acd00-aca2-11ea-9cb0-b4f33f034c93.png)

### Step 4 - Create pull request
- after pushing to the server
- go to your repository on GitHub web site.
- go to `Pull requests` tap.

![image](https://user-images.githubusercontent.com/16289510/84482088-cdc15b00-ac9f-11ea-9c63-0466dbfebf7d.png)
- then new pull request

![image](https://user-images.githubusercontent.com/16289510/84482161-e893cf80-ac9f-11ea-9699-21da0dabd2c7.png)
- select your branch in right drop down

![image](https://user-images.githubusercontent.com/16289510/84482283-20027c00-aca0-11ea-9c14-64b700f197ca.png)
- leave left one as it is.
- then press `Create pull request` button.
- then press `Save`, you can write description if you want.