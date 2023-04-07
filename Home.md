# Integrate Pytest
Follow the following instructions

1. Install the following requirements

```
pytest==7.2.2                               # https://github.com/pytest-dev/pytest
pytest-django==4.5.2                        # https://github.com/pytest-dev/pytest-django
pytest-xdist==3.2.1                         # https://github.com/pytest-dev/pytest-xdist
pytest-factoryboy==2.5.1                    # https://github.com/pytest-dev/pytest-factoryboy
pytest-sugar==0.9.6                         # https://github.com/Teemu/pytest-sugar/
pytest-ordering==0.6                        # https://github.com/ftobia/pytest-ordering
tox==4.4.11                                 # https://github.com/tox-dev/tox
```
2. Create a tests file named `tests.py` in the project directory and pest the 
```
from Eshop.settings import *

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
        "LOCATION": "",
    }
}
```
3. Create a .ini file named `pytest.ini` in the root directory and pest the followings
```
[pytest]
DJANGO_SETTINGS_MODULE=Eshop.tests

# addopts = -p no:warnings
addopts = -p no:warnings --reuse-db

python_files = tests.py test_*.py *_tests.py *_test
;filterwarnings =
;    ignore:.*U.*mode is deprecated:DeprecationWarning

```
4. Create test file in any app and write test case on it. Note: the file/test case should starts with `test`.
5. And run `pytest` 

