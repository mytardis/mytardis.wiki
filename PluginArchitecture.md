# Introduction[](#Introduction)

To allow modification to the Tardis functionality without needing to
fork the project a modular design will be adopted. This document
describes proposed method. Some examples of proposed modularity are
including extra information in sections of views and functionality
hidden in extra tabs.

# Details[](#Details)

Django application required configuration to be contained within a
settings.py file that describes how the database is connected and
associated plugin configuration.

Each plugin will be responsible for conforming to Django best practice
for creating reusable apps.

# References[](#References)

-   [Automagically import settings from installed
    applications](http://djangosnippets.org/snippets/573/)
-   [django-app-plugins](http://code.google.com/p/django-app-plugins/)

