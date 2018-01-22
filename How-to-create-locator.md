For finding locator better use **Chrome** browser

## Steps:

### Work in browser
* Go to web pages from where you want go get a locator ([google](https://www.google.com) )
* Find needed locator (search field for example) and right click on it and click "Inspect element" 

![inspectElement.png](https://bitbucket.org/repo/AgrajXp/images/3998909895-inspectElement.png)

* Selected locator will be find automatically in DOM 

![findElement.png](https://bitbucket.org/repo/AgrajXp/images/104966125-findElement.png)

* Right click on locator in DOM and click *Copy -> Copy XPath*

![copyXpath.png](https://bitbucket.org/repo/AgrajXp/images/2706183812-copyXpath.png)

>  You can copy any type of locator, but XPath is easier to read

### Work in PyCharm
* Go to project in PyCharm (project -> framework -> locators.py)
* Create new class for your new page (or currently created page) `class GoogleSearchLocators:`
* Create new variable in class with copied XPath from site `search_field = (By.XPATH,"//*[@id='lst-ib']")` , where **search_field** is a name of your variable; **By.XPATH** type of locator to search; **"//*[@id='lst-ib']"** copied locator path from site.

![createdLocator.png](https://bitbucket.org/repo/AgrajXp/images/3151906675-createdLocator.png)



# SUCESS!
You have been created you first locator in this framework.

Go to the **[How to create test method](https://bitbucket.org/RomanPobotin/testframework/wiki/How%20to%20create%20test%20method)** page to understand how to use your locators.