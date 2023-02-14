**[Pytest-qatouch](https://pypi.org/project/pytest-qatouch/) is a [pytest](https://docs.pytest.org/) plugin that automatically reports your [pytest](https://docs.pytest.org/) execution to your [qatouch](https://www.qatouch.com/) project.**

> **Hey! :wave: You can check out this video to get started or read the following sections**
>  [![Qatouch integration with pytest](images/Thumbnail.png)](https://www.youtube.com/watch?v=tC_qbNr_M0k 'Qatouch integration with pytest')


# Get started
### Let's create a simple [pytest](https://docs.pytest.org/) project
- Create a new folder/directory and open your favorite editor "here I am using VSCode"
```bash
mkdir pytest-qatouch-example
code ./pytest-qatouch-example
```

- [Optional step] Create a new python virtual environment, activate it and update pip with other tools or use your current environment and skip this step
```bash
python -m venv env
env/Scripts/activate.bat # For windows or env/Scripts/activate.sh for Linux
python -m pip install -U pip wheel setuptool
```

- Install [pytest](https://pypi.org/project/pytest/) and [pytest-qatouch](https://pypi.org/project/pytest-qatouch/)
```bash
pip install pytest pytest-qatouch
```

- Create a [pytest configuration file](https://docs.pytest.org/en/7.1.x/reference/customize.html#pytest-ini) with your configurations "Here I will use a `pytest.ini` file, so create one and add the following configurations"

```ini
[pytest]


addopts =
    --verbose


testpaths =
    tests
```
> It just tills `pytest` to be verbose "log more info" and to look for the tests under the `./tests` folder

- Create a test file "test_pytest_qatuch_plugin.py" under the `./tests` folder and add the following code
```python
import pytest

def test_for_testcase_0001():
    # Whatever the things you do here, in the end, it will be a passed test
    assert 1+1+1 == 3


def test_for_testcase_0002():
    # Whatever the things you do here, in the end, it will be a failed test
    assert 1+1+1 == 1


@pytest.mark.parametrize(
    "num1,num2",
    [
        pytest.param(8, 10),
        pytest.param(0, 10)),
        pytest.param(1, 4),
    ],
)
def test_sum_greater_than10(num1, num2):
    assert num1+num2 >= 10

```
- Run[pytest](https://pypi.org/project/pytest/) to make sure everything work fine
```bash
pytest
```

### Create a testrun in your [qatouch](https://www.qatouch.com/) project, and save the needed configurations
* Log to your [qatouch portal](https://login.qatouch.com/signin) and open one of your projects or create a dummy one
* Create or open a test run with all or some of your test cases
* In the test run header press the "Config" button
![test run header](./images/testrun-header.png)
* Save the configuration values that appear in the `webdriver.io` or `cypress` tab as they will be used in the following steps
![the configurations](./images/integration-config.png)


> **:information_source: Note** 
> At this point you know the values for
> * `qatouch-subdomain:` which is the `domain` you retrieved for `webdriver.io` or `cypress` tab    
> * `qatouch-api-token:` which is the `apiToken` you retrieved for `webdriver.io` or `cypress` tab
> * `qatouch-project-key:` which is the `projectKey` you retrieved for `webdriver.io` or `cypress` tab
> * `qatouch-testrun-key:` which is the `testRunId` you retrieved for `webdriver.io` or `cypress` tab  


### Link your [pytest](https://docs.pytest.org/) project by your [qatouch](https://www.qatouch.com/) testrun

* Open the previously created test file "test_pytest_qatuch_plugin.py" and mark each test by the corresponding test case in your [qatouch portal](https://login.qatouch.com/signin) like int he code below
```python
import pytest
from pytest_qatouch import qatouch # need to import this to mark each test and let pytest know each test corresponds to what in qatouch

@qatouch.TR(1) # Which corresponds to the test case TC0001/TR0001 
def test_for_testcase_0001():
    # Whatever the things you do here in the end it will be a passed test
    assert 1+1+1 == 3

@qatouch.TR(2) # Which corresponds to the test case TC0002/TR0002 
def test_for_testcase_0002():
    # Whatever the things you do here in the end it will be a failed test
    assert 1+1+1 == 1


@pytest.mark.parametrize(
    "num1,num2",
    [
        pytest.param(8, 10,marks=qatouch.TR(3)), # Which corresponds to the test case TC0003/TR0003 
        pytest.param(0, 10,marks=qatouch.TR(4)), # Which corresponds to the test case TC0004/TR0004 
        pytest.param(1, 4,marks=qatouch.TR(5)),  # Which corresponds to the test case TC0005/TR0005 
    ],
)
def test_sum_greater_than10(num1, num2):
    assert num1+num2 >= 10
```

> **:information_source: Note** In my case I will link the following test cases from my [qatouch portal](https://login.qatouch.com/signin)
> ![the test cases](./images/linked-test-cases.png)

Create a [pytest configuration file](https://docs.pytest.org/en/7.1.x/reference/customize.html#pytest-ini) with your configurations "Here I will use a `pytest.ini` file, so create one and add the following configurations"

* Update the [pytest configuration file](https://docs.pytest.org/en/7.1.x/reference/customize.html#pytest-ini) with your qatouch configurations in your `pytest.ini` and add the following

```ini
[pytest]

addopts =
    --verbose
    --qatouch= <True/False>
    --qatouch-subdomain= <YourDomain>
    --qatouch-api-token= <YourToken>
    --qatouch-project-key= <YourProjectKey>
    --qatouch-testrun-key= <YourTestRunKey>


testpaths =
    tests
```
Or you can do the following
```ini
[pytest]

addopts =
    --verbose
    --qatouch= <True/False>
    --qatouch-subdomain= <YourDomain>
    --qatouch-api-token= <YourToken>
    --qatouch-project-key= <YourProjectKey>
    --qatouch-testrun-key= <YourTestRunKey>

testpaths =
    tests
```
> **:information_source: Note** 
> You can override any value in the configuration file while running `pytest` from the cli like for example
> If enabled `qatouch` and want to disable it or change the default `testrun-key` you add in the configuration file you can do like the following 
```bash
pytest --qatouch=False
```
```bash
pytest --qatouch-testrun-key=<AnotherTestRunKey>
```


### Run [pytest](https://docs.pytest.org/) :tada:
Just run `pytest` in your terminal, and after it finishes it should report your execution to your [qatouch portal](https://login.qatouch.com/signin)


### Some final notes
* If you want to have multiple configurations (different combinations of configurations for different purposes ), you need to create differently file for each one and pass that file to `pytest` while running from the cli, like the following 

```bash
pytest -c .\qatouch-config.ini # or any-custom-file.ini

```

