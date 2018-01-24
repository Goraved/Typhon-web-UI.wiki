### Check API test creation video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/J_dkV3r3Ox4/0.jpg)](https://www.youtube.com/watch?v=J_dkV3r3Ox4)


## Pre conditions ##
* Fill MAIN_API_URL field in config.ini
* Fill authorization fields in DICTIONARY


## Steps ##
* In folder (framework -> tests -> API) create new test suite (test_api.py)
* Make 1 important import:
```
from tests.API.test_base import *
```
* Create test class which will be your test suite with inheritance to base test class *TestBase* : 
```
@pytest.allure.feature('API')
class TestApi(TestBase):
```
* Create setup method for your test suite:
```
@classmethod
def setUpClass(cls):
    super(TestApi, cls).setUpClass()
```
* Write you first test to check positive status (200):
```
    @pytest.allure.story('01 - Check API status') # Name of your test
    @pytest.allure.testcase('[link to test case]', name=TEST_CASE) # Test case link
    @pytest.allure.link(MAIN_API_URL + '/users/login', name='[API name]') # Link to API
    def test_01_status(self): # Test method 
        url = MAIN_API_URL + '/users/login' # Link to your specific URL
        data = dict(
            username=DICTIONARY.get('admin_login'), # Authorization login
            password=DICTIONARY.get('admin_pass') # Authorization password
        )
        content_type = 'application/x-www-form-urlencoded' # API body type
        TestBase.response = requests.post(url, data, content_type) # Base method to execute API
        token = get_value('access_token', TestBase.response) # Method which will get needed value (status)
        self.assertTrue(TestBase.response.status_code == 200, 'Status is %s' % TestBase.response.status_code) # Test assertion
```
* Run test using pytest

# SUCCESS!! 
You have been created your first automation API test using current framework!

## Full test code looks like ##

```
from tests.API.test_base import *


@pytest.allure.feature('API')
class TestApi(TestBase):
    @classmethod
    def setUpClass(cls):
        super(TestApi, cls).setUpClass()

    @pytest.allure.story('01 - Check API status')
    @pytest.allure.testcase('[link to test case]', name=TEST_CASE)
    @pytest.allure.link(MAIN_API_URL + '/users/login', name='[API name]')
    def test_01_status(self):
        url = MAIN_API_URL + '/users/login'
        data = dict(
            username=DICTIONARY.get('admin_login'),
            password=DICTIONARY.get('admin_pass')
        )
        content_type = 'application/x-www-form-urlencoded'
        TestBase.response = requests.post(url, data, content_type)
        token = get_value('access_token', TestBase.response)
        self.assertTrue(TestBase.response.status_code == 200, 'Status is %s' % TestBase.response.status_code)
```