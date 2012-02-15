Welcome to the MyTardis GitHub repository. This wiki contains information for developers, ideas about features under development, and information about the MyTardis community itself. For installation instructions, user documentation and documentation of existing features, see <http://mytardis.readthedocs.org/en/latest/index.html>

As of early 2012, the MyTardis community consists of developers from Monash University, VeRSI, RMIT University, University of Queensland, Latrobe University, the Australian Synchrotron, [Intersect](http://www.intersect.org.au) and probably others. New developers are welcome: join the mailing list at <http://groups.google.com/group/tardis-devel>

### Deployments/development sites
(_This list subject to wild inaccuracy - please update_)

 * Monash (protein crystallography)
 * Latrobe
 * University of Melbourne (protein crystallography)
 * RMIT "DC Tardis" - high performance computing physics simulations
 * RMIT "MicroTardis" - microscopy/microanalysis
 * University of Queensland - microscopy/microanalysis

### Filters
Filters extract metadata from ingested data files. If MyTardis "supports" a data file format, it means there is a filter for it.

 * Microscopy
   * FEI Quanta 200 (.tif)
   * FEI Nova NanoSEM 200 (.tif)
   * EDAX Genesis spectrum file (.spc)
   * Moran Scientific spectrum file (.spt)
   * Philips XL30 (.tif) - _under development as of January 2012_
 * _to be completed_

### Features 
| **Feature** | **App** | **Version/fork** |
|:--|:--|:--
|**Experiment/dataset organisation**
|Create experiment and dataset manually | Core |
|Select files to ingest from staging area| Core |
|**Access control**
|Manage group ACLs per experiment| Core
|Make experiment public within MyTardis | Core
|Publish to tardis.edu.au | ?
|Publish to Research Data Australia | ?
|Share token with external users | ?
|**Metadata**
|Define custom schemas | Core
|Apply filters to extract metadata | Core
|Microscopy-specific filters| MicroTardis
|**Data preview**
|Image preview (.tif) | MicroTardis
|Spectrum graph (.spc) | MicroTardis
|**Harvest**
|METS ingest (experiment) by web service| Core
|Experiment ingest by Atom | AtomHarvest
|Track status of ingest | Ruggedisation
|Track status of file transfer | Transfer

### Apps
Tardis apps are native Django apps which provide chunks of functionality. This is how Tardis can cater to different disciplines, institutions or workflows without containing all the code for everyone in a single download.

* [[List of apps]]

### Ideas under development
 * [[Status reporting]]