# NEW!
There is present automation deploy of framework to **Linux OS**. Steps to use it:

1. Download [linux_deploy.sh](https://bitbucket.org/RomanPobotin/testframework/src/6c5fbfe30a9bcf7735a2293ff27e4d8d45193119/installation/linux_deploy.sh?at=master&fileviewer=file-view-default) file from repository. (click on file and  `Save as`)
1. Extract file to Desktop
1. Run terminal on linux and go to Desktop `cd Desktop`
1. Run `sh ./linux_deploy.sh`
1. Wait until finish
1. Open cloned project from PycharmProjects using PyCharm and continue setup from point **Create virtual environment**

## Preconditions
* Install [Python 3+](https://www.python.org/downloads/)
* Install [PyCharm](https://www.jetbrains.com/pycharm/)
* Install pip (open terminal and paste `python get-pip.py` ) 
* Install [Java](https://www.java.com/en/) 
* Install [PowerShell](https://www.microsoft.com/en-us/download/details.aspx?id=34595) (if OS is Windows)
* Install [Git](https://git-scm.com/downloads)
* Install [Git bash](https://git-scm.com/download/win) (if OS is Windows)
* Install [Brew](https://brew.sh/) (if OS is Mac)
* Install [Allure](https://bitbucket.org/RomanPobotin/testframework/wiki/How%20to%20use%20allure%20reports)

## Clone project
*   Open terminal or bash if Windows and choose directory for project (`cd PyCharmProjects`; `mkdir automation_tests`; `cd automation_tests`)
*   Clone project (paste to opened terminal `git clone https://RomanPobotin@bitbucket.org/RomanPobotin/testframework.git`)
*   Open project via PyCharm
*   Sync latest changes from **dev** branch `git pull origin dev`
*   Change current using branch to **dev**

![changeBranch.png](https://bitbucket.org/repo/AgrajXp/images/531776633-changeBranch.png)

## Create virtual environment
Run [venv.sh](https://bitbucket.org/RomanPobotin/testframework/src/eb7463c9df92eefbdfe1e04705d9748b672d164e/venv.sh?at=master&fileviewer=file-view-default) file

## Install all needed packages
*   In PyCharm open terminal at the bottom and paste `pip3 install -r requirements`

## Set *py.test* as test runner by default 
To set it you need to go by path:
`File -> Settings -> Tools -> Python Integrated Tools`
and then select **py.test** in *Default test runner* dropdown.
![defaultRunner.png](https://bitbucket.org/repo/AgrajXp/images/3346029530-defaultRunner.png)

## Test run
*   Right click on **tests** directory and choose **Run 'PyTest in tests'** to run all the tests 

![runTests.png](https://bitbucket.org/repo/AgrajXp/images/971242919-runTests.png)