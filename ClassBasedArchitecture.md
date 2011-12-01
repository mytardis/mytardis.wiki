# Introduction[](#Introduction)

myTARDIS’ views.py is 1220 lines. views.py was created by Django to
correspond to each page loaded. That said, much of the code in myTARDIS’
views.py should be shifted to their own files/classes and divorced from
the page functionality.

Furthermore, some functions such as get\_accessible\_experiments have no
page associated with them and hence have no place in views.py.

## Class Views in Django[](#Class_Views_in_Django)

Reference:
[http://stackoverflow.com/questions/742/class-views-in-django](http://stackoverflow.com/questions/742/class-views-in-django)

Since many pages in TARDIS exist purely to display a database object's
metadata (eg. experiment) and their children (eg. dataset datafile), it
makes sense to create 'class views' in TARDIS. That is, a class that
interfaces with a particular model object and provides accessor methods
for security, query and display.

One benefit of this design is base object view classes can be inherited
by new classes if a model needs to be processed and/or displayed in a
different way, but using some of the same accessors.

# Example View Classes[](#Example_View_Classes)

-   BaseView
-   ExperimentView
-   DatasetView
-   DatafileView
-   ParameterSetView

Examples of some functions that can reside in their appropriate view
classes are:

-   add\_access\_experiment
-   remove\_access\_experiment
-   retrieve\_access\_list (to be changed to
    retrieve\_experiment\_access\_list to reflect finer grained
    permissions)

### Object Accessors[](#Object_Accessors)

The following functions in views.py are used to retrieve
owned/accessible objects (experiments/datasets/datafiles).

-   get\_accessible\_experiments
-   get\_accessible\_datafiles\_for\_user
-   get\_owned\_experiments

Either these functions can reside within class views for the applicable
model, or perhaps be part of a custom model manager (ie. functions
within the model definitions themselves see:
[http://www.djangoproject.com/documentation/models/custom\_managers/](http://www.djangoproject.com/documentation/models/custom_managers/))

### Security Decorators[](#Security_Decorators)

A decorator is a special annotation in Django that sits above a view
function. Typical decorator use is restricting access to certain pages
to certain users. There is the default decorator login\_required, but
developers can create custom decorators.

See
[http://docs.djangoproject.com/en/dev/topics/auth/\#django.contrib.auth.decorators.login\_required](http://docs.djangoproject.com/en/dev/topics/auth/#django.contrib.auth.decorators.login_required)
for an example.

MyTARDIS currently uses 4 decorators:

-   experiment\_ownership\_required
-   experiment\_access\_required
-   dataset\_access\_required
-   datafile\_access\_required

and a set of functions used by these as such

-   has\_experiment\_access
-   has\_dataset\_access
-   has\_datafile\_access
-   in\_group

They currently live in views.py. Perhaps a **SecurityDecorators.py**
file should be created to house these. I'm not sure if it's good
practice to encapsulate custom decorators within a class.

### 
