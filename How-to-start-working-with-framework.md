### [Linux Setup](https://github.com/Goraved/testing_framework/wiki/Linux-setup) (Specific installation for linux OS)



***
### Check Windows installation video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/6GV5s4D0G_I/0.jpg)](https://www.youtube.com/watch?v=6GV5s4D0G_I)


## Preconditions
* Install [Python 3+](https://www.python.org/downloads/)
* Install [PyCharm](https://www.jetbrains.com/pycharm/)
* Install pip (open terminal and paste `python get-pip.py` ) (For Mac)
* Install [Java](https://www.java.com/en/download/help/download_options.xml)
* Install [PowerShell](https://www.microsoft.com/en-us/download/details.aspx?id=54616) (if OS is Windows < 10). Powershell should has version 3+. If you have Windows 7, you will meet a lot of troubles to install it. This [link](https://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx) extremely helped me with.
* Install [Git](https://git-scm.com/downloads)
* Install [Git bash](https://git-scm.com/download/win) (if OS is Windows)
* Install [Brew](https://brew.sh/) (if OS is Mac)
* Install [Allure](https://github.com/Goraved/testing_framework/wiki/How-to-use-allure-reports)

## Clone project
*   Open terminal or bash if Windows and choose directory for project (`cd PyCharmProjects`; `mkdir automation_tests`; `cd automation_tests`)
*   Clone project (paste to opened terminal `git clone https://github.com/Goraved/testing_framework.git`)
*   Open project via PyCharm
*   Sync latest changes from **dev** branch `git pull origin dev`
*   Change current using branch to **dev**

![changeBranch.png](https://bitbucket.org/repo/AgrajXp/images/531776633-changeBranch.png)

## Create virtual environment
Run [venv.sh](https://github.com/Goraved/testing_framework/blob/master/venv.sh) file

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