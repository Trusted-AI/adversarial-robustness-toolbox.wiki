This page details some of our experience with writing Python 2 and 3 compatible code.

### Libfuture

ART uses libfuture to ensure Python 2 and 3 compatibility. The following line should be included at the top of each newly created `.py` file:
```
from __future__ import absolute_import, division, print_function, unicode_literals
```

### Type checking

Use methods from the family `is*` (e.g. `isinstance`) for type checking instead of calls to `type` and exact type checking.

### Strings
When testing if an object is a string, use the `six` package to cover all string types. Here is an example
```
import six

my_var = 'abc'
if isinstance(my_var, six.string_types()):
    # do something
    ...
```

### Custom `__setattr__` and `__getattr__`
Avoid implementing custom `__setattr__` and `__getattr__` methods. Their resolution behavior varies between Python2 and 3. See more [here](https://hynek.me/articles/hasattr/).
