# [Pytest-qatouch](https://pypi.org/project/pytest-qatouch/) is a [pytest](https://docs.pytest.org/) plugin that automatically reports your [pytest](https://docs.pytest.org/) execution to your [qatouch](https://www.qatouch.com/) project.

> **Hey! :wave: You can checkout this video to get started or read the following sections**
>
>  [![Qatouch integration with pytest](.github/images/Thumbnail.png)](https://www.youtube.com/watch?v=tC_qbNr_M0k 'Qatouch integration with pytest')


# Get started
### Let's create a simple [pytest](https://docs.pytest.org/) project
- Create a new folder/directory and open your favorite editor "here I am using VSCode"
```bash
mkdir pytest-qatouch-example
code ./pytest-qatouch-example
```

- [Optional step] Create a new python virtual environment, activate it and update pip with other tools or use your current enviroment and skip this step
```bash
python -m venv env
env/Scripts/activate.bat # For windows or env/Scripts/activate.sh for linux
python -m pip install -U pip wheel setuptool
```

- Install [pytest](https://pypi.org/project/pytest/) and [pytest-qatouch](https://pypi.org/project/pytest-qatouch/)
```bash
pip install pytest pytest-qatouch
```

- Create a [pytest configuration file](https://docs.pytest.org/en/7.1.x/reference/customize.html#pytest-ini) with your configurations "Here I will use a `pytest.ini` file, so create one and add the following configurations"

```bash
[pytest]


addopts =
    --verbose


testpaths =
    tests

```

### Create a test run in your [qatouch](https://www.qatouch.com/) project, and save the need configurations

### Link your [pytest](https://docs.pytest.org/) project by your [qatouch](https://www.qatouch.com/) testrun

### Run [pytest](https://docs.pytest.org/) :tada:
