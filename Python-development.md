libfsext comes with Python-bindings named pyfsext.

Below are examples how use pyfsext.
They assume you have a working version of pyfsext on your system.
To build pyfsext see [Building](Building).

# Import

To be able to use pyfsext in your Python scripts add the following import:

```
import pyfsext
```

# Get version

The get_version() module function can be used to retrieve the version of the pyfsext.

```
pyfsext.get_version()
```

This will return a textual string (Unicode) that contains the libfsext version.
Since pyfsext is a wrapper around libfsext it does not have a separate version.

# Also see

```
import pyfsext

help(pyfsext)
help(pyfsext.None)
```

