


```python

import functools
import time

def time(func):
    """ template for decorators """

    @functools.wraps(func)
    def _wrapper(*args, **kwargs):
        value = func(*args, **kwargs)
        return value

    return _wrapper
```
