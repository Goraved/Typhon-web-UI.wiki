### [Linux Setup](https://github.com/Goraved/testing_framework/wiki/Linux-setup) (Specific installation for linux OS)



***
### Check Windows installation video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/6GV5s4D0G_I/maxresdefault.jpg)](https://www.youtube.com/watch?v=6GV5s4D0G_I)


## Preconditions
* Install [Python 3+](https://www.python.org/downloads/)
* Install [PyCharm](https://www.jetbrains.com/pycharm/)
* Install pip (open terminal and paste `python get-pip.py` )
* Install [Java](https://www.java.com/en/download/help/download_options.xml)
* Install [PowerShell](https://www.microsoft.com/en-us/download/details.aspx?id=54616) (if OS is Windows). Powershell should has version 3+. If you have Windows 7, you will meet a lot of troubles to install it. This [link](https://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx) extremely helped me with.
* Install [Git](https://git-scm.com/downloads)
* Install [Git bash](https://git-scm.com/download/win) (if OS is Windows)
* Install [Brew](https://brew.sh/) (if OS is Mac)
* Install [Allure](https://code.adyax.com/amarkova/Adyax_testing_framework-by-Roman-Pobotin/wikis/how-to-use-allure-reports)

## Clone project
*   Open terminal or bash if Windows and choose directory for project (`cd PyCharmProjects`; `mkdir automation_tests`; `cd automation_tests`)
*   Clone project (paste to opened terminal `git clone https://code.adyax.com/amarkova/Adyax_testing_framework-by-Roman-Pobotin.git`)
*   Open project via PyCharm
*   Sync latest changes from **dev** branch `git pull origin dev`
*   Change current using branch to **dev**

![changeBranch.png](https://bitbucket.org/repo/AgrajXp/images/531776633-changeBranch.png)

## Pycharm settings
1.  Open cloned project from PycharmProjects using PyCharm
1. Go to File -> Settings (Ctrl+Alt+S) -> Project: [name] -> Project Interpreter
![pycharmSettings.png](https://bitbucket.org/repo/AgrajXp/images/2433984178-pycharmSettings.png)
1.  Open Project Interpreter drop-down and click *Show All...*
1.  Click on plus button (**+**), then *Add local*
1.  Choose *Virtualenv Environment* at left panel
1.  Choose *New environment* radio button
1.  Choose *python 3+* in Base interpreter and submit form
![pythonInter.png](https://bitbucket.org/repo/AgrajXp/images/177697661-pythonInter.png)
1.  Wait for creating virtual env and close *Project Interpreters* modal window. If you get an error (on Windows), please download [Visual C](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
1.  Apply settings windows and wait for loading
1.  click OK to close it
1.  Open requirements.txt file
1.  At top of the page click *Install requirements* on notification message
![requirementsInstall](/uploads/a7bab3c04c40d8cf832105a33a68c6f9/requirementsInstall.png)

## Set *py.test* as test runner by default 
To set it you need to go by path:
`File -> Settings -> Tools -> Python Integrated Tools`
and then select **py.test** in *Default test runner* dropdown.
![defaultRunner.png](https://bitbucket.org/repo/AgrajXp/images/3346029530-defaultRunner.png)

## Test run
*   Right-click on **tests** directory and choose **Run 'PyTest in tests'** to run all the tests 

![runTests.png](https://bitbucket.org/repo/AgrajXp/images/971242919-runTests.png)