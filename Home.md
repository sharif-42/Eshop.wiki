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
2. Create a tests file in the project directory and pest the 
```
from Eshop.settings import *

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
        "LOCATION": "",
    }
}
```


