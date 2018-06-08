### Check UI test creation video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/3mB8a3cOobU/0.jpg)](https://www.youtube.com/watch?v=3mB8a3cOobU)

## Pre conditions:
* Need to understand [how to create locators](https://bitbucket.org/RomanPobotin/testframework/wiki/How%20to%20create%20locator)
* Need to understand [how to create test methods](https://bitbucket.org/RomanPobotin/testframework/wiki/How%20to%20create%20test%20method)
* Test_method file

![testMethodPage.png](https://bitbucket.org/repo/AgrajXp/images/2068128070-testMethodPage.png)

* Locators file

![googleLocators.png](https://bitbucket.org/repo/AgrajXp/images/574395549-googleLocators.png)


## Page structure
* Go to project in PyCharm (project -> tests -> UI)
* Create new test suite file (test_google.py)
* Add 2 imports:

```
from tests.test_base import TestBase
from framework.pages.google_search_page import *
```

* Add class with test suite name and make inheritance of page (BasePage)

`class TestGoogle(TestBase):`

![testSuiteStructure.png](https://bitbucket.org/repo/AgrajXp/images/1241670180-testSuiteStructure.png)

## Setup test suite
* Add setup method to setup web driver to test suite

```
    @classmethod
    def setUpClass(cls):
        super(TestGoogle, cls).setUpClass()
        cls.google_page = GoogleSearchPage(cls.driver)
        cls.google_page.go_to_google_page()
```


>  **AWARE!** setUpClass should be present in ALL test suites

## Creating tests
* Add test to check the search function

```
    def testCheckSearch(self):
        self.assertTrue(self.google_page.search_field_present()) # Check search field present
        self.google_page.search_text() # Use search
        self.assertTrue(self.google_page.check_page_title_equal_search()) # Check search works correctly
```

>  **AWARE!** All test function names should be started from **test** (testCheckSearch)

* Save changes

## Test run
* Right click on test suite file and click "Run test"

![runTests.png](https://bitbucket.org/repo/AgrajXp/images/2412136771-runTests.png)

* Check results

![testResult.png](https://bitbucket.org/repo/AgrajXp/images/3782884507-testResult.png)


# SUCCESS!! 
You have been created your first automation UI test using the current framework!