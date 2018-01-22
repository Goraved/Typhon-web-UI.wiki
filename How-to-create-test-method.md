Test methods needs to execute all actions in your tests according to their pages.

# Steps:

## Page structure
* Go to project in PyCharm (project -> framework -> pages)
* Create new *.py* file for each site pages (Create or Open google_search_page.py)
* Add 2 imports to page :

```
from framework.base_page import BasePage
from framework.locators import *
```
* Add class with page name and make inheritance of page (BasePage) 

`class TicketsPage(BasePage):`

![methodStructure.png](https://bitbucket.org/repo/AgrajXp/images/4279841096-methodStructure.png)

## Creating method
* Add new method to check that search field present 

```
    def search_field_present(self):
        return self.is_element_present(*GoogleSearchLocators.search_field)
```
* Add new method to type text into search field and submit 

```
    def search_text(self):
        self.type("What is selenium?",*GoogleSearchLocators.search_field)
        self.press_enter(*GoogleSearchLocators.search_field)
```

# SUCCESS! 

You have been created your first test method!

Go to the **[How to create test scenario](https://code.adyax.com/SephoraONE/automated-tests/wikis/How-to-create-test)** page to understand how to use your test methods.