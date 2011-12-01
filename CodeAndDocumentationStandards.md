\# MyTardis Code and Documentation Standards

# Introduction[](#Introduction)

This page details the standards adhered to by the MyTardis development
community.

Please see [DevelopmentCycle](DevelopmentCycle) for a
description of the use of the code repository, code branches, code
reviews, etc.

# Code[](#Code)

Code layout follows [PEP-8 Style Guide for Python
Code](http://www.python.org/dev/peps/pep-0008/)

-   PythonTidy can be used to auto-format code.

Comments follow [PEP-257 Docstring
Conventions](http://www.python.org/dev/peps/pep-0257/)

Function calls are done using named arguments:
[http://diveintopython.org/power\_of\_introspection/optional\_arguments.html](http://diveintopython.org/power_of_introspection/optional_arguments.html)

~~~~ {.prettyprint}
datafile = Dataset_File(dataset=d, filename=filename, url=url, size=ep.getFileSize(fileid), protocol=protocol)
~~~~

Exception are caught **explicitly** (IOError, AttributeError, ...):
[http://diveintopython.org/file\_handling/index.html](http://diveintopython.org/file_handling/index.html)

~~~~ {.prettyprint}
try:
    # limit the number of lines here!
    file = open(filename)
except IOError: 
    logger.exception('Exception raised: ') # stack trace will be added
finally:
    # do some clean-up stuff here if necessary
~~~~
