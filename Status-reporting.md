**_Issue under discussion (January 2012)_**

The "Tardis ruggedisation" and Microtardis projects have uncovered a need:
 * Tardis is populated with data that comes from upstream sources
 * These upstream sources can become unavailable for a variety of reasons (servers down, authentication breaks, script failure...)
 * Users need to be able to find out whether their data sources are available
 * System administrators need to be notified when data sources become unavailable
 * However, Tardis cannot directly find this information out: each environment is different, and network architectures may prevent this

### Suggested approach (Steve B)
 1. Local scripts monitor availablity of data sources
 1. When a status changes, the script informs Tardis
  1. At its simplest, this can be done by hitting a web address (ie, my.tardis:8000/status/set/instrument3/down/Server%20could%20not%20be%20reached.)
  1. Better approaches? (RabbitMQ?)
 1. Tardis informs system administrators as appropriate
 1. A status page (perhaps a box integrated into the main page) shows the current status of each data source.

### Comments