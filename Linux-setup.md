### Check installation video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/p707gdbgniA/maxresdefault.jpg)](https://www.youtube.com/watch?v=p707gdbgniA)

## Preconditions
There is present automation deploy of the framework to **Linux OS**. Steps to use it:
1. Download [linux_deploy.sh](https://raw.githubusercontent.com/Goraved/testing_framework/master/installation/linux_deploy.sh) file from repository. (right click on the link and `Save as`)
1. Extract file to Desktop
1. Run terminal on Linux and go to Desktop `cd Desktop`
1. Run `sh ./linux_deploy.sh`
1.  Wait until finish

## Pycharm settings
1.  Open cloned project from PycharmProjects using PyCharm
1. Go to File -> Settings (Ctrl+Alt+S) -> Project: [name] -> Project Interpreter

![pycharmSettings.png](https://bitbucket.org/repo/AgrajXp/images/2433984178-pycharmSettings.png)

1.  Open Project Interpreter drop-down and click *Show All...*
1.  Click on plus button (**+**), then *Add local*
1.  Choose *Virtualenv Environment* at left panel
1.  Choose *New environment* radio button
1.  Choose *python 3+* in Base interpreter and submit the form

![pythonInter.png](https://bitbucket.org/repo/AgrajXp/images/177697661-pythonInter.png)

1.  Wait for creating virtual env and close *Project Interpreters* modal window
1.  Apply settings windows and wait for loading
1.  click OK to close it
1.  Open requirements.txt file
1.  At top of the page click *Install requirements* on the notification message
![requirementsInstall.png](https://bitbucket.org/repo/AgrajXp/images/3729051850-requirementsInstall.png)

## Create a Virtual environment with all needed packages
1.  Run venv.sh

## SUCCESS! 
Now you can use the framework.