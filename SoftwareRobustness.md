# Software Robustness[](#Software_Robustness)

## Logging[](#Logging)

Logging should be configured as a global step and probably setup within
the
[settings.py](http://stackoverflow.com/questions/342434/python-logging-in-django)
file. The actual
[configuration](http://docs.python.org/release/2.6.2/library/logging.html#configuring-logging)
of the logging could happen within either the settings.py or from an
external configuration file

## Testing[](#Testing)

Stub

## Packaging/Deployment[](#Packaging/Deployment)

### eggs[](#eggs)

Pros

-   Dependency Management
-   Platform independent

Cons

-   Don't integrate with OS package management.

### tarball[](#tarball)

Pros

-   Platform independent
-   Simple

Cons

-   No dependency management

### Buildout[](#Buildout)

Pros

-   Dependency Management
-   Platform independent
-   uses config files.
-   installs python dependencies out of system python path

Cons

-   Another tool, another layer.

## References[](#References)

-   [Django
    Buildout](http://www.justanothercodemonkey.com/2009/08/deploying-django-with-buildout.html)

