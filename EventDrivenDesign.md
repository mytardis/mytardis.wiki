# Introduction[](#Introduction)

For website to provide a responsive and reliable experience it need to
return a response to the user before a time consuming task completes. To
allow the tasks to be run in the background we will adopt an event
driven architecture based around AMQP.

![image](http://lh5.ggpht.com/_P2Y3oCRW-Z4/TIQuDzGdRhI/AAAAAAAAAGs/aAmmfmTf3Hk/tardis.png)

Current ingestion workflow.

# Possible Solutions[](#Possible_Solutions)

## Carrot[](#Carrot)

Carrot seems like the most likely python client to adopt, it even comes
with a
[DjangoBrokerConnection](http://packages.python.org/carrot/reference/carrot.connection.html#carrot.connection.DjangoBrokerConnection)
factory that uses the settings.py to store the connection information.

# Refrences[](#Refrences)

-   [Carrot](http://packages.python.org/carrot/index.html)
-   [Message Queue
    Evaluation](http://wiki.secondlife.com/wiki/Message_Queue_Evaluation_Notes)

