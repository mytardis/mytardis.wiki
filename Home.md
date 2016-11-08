Welcome to the [MyTardis](http://www.mytardis.org/) GitHub repository. This wiki contains information for developers, ideas about features under development, and information about the MyTardis community itself. For installation instructions, user documentation and documentation of existing features, see <http://mytardis.readthedocs.org/en/latest/index.html>

As of early 2012, the MyTardis community consists of developers from Monash University, VeRSI, RMIT University, University of Queensland, La Trobe University, the Australian Synchrotron, [Intersect](http://www.intersect.org.au) and probably others. New developers are welcome: join the mailing list at <http://groups.google.com/group/tardis-devel>

### Deployments/development sites
(_This list subject to wild inaccuracy - please update_)

 * [Monash (protein crystallography)](https://mytardis.its.monash.edu.au)
 * [NeCTAR Characterisation Virtual Lab - Monash Biomedical Imaging](http://115.146.85.247/)
 * [Monash (Proteomics)](http://vera183.its.monash.edu.au)
 * La Trobe University
 * University of Melbourne (protein crystallography)
 * RMIT "HPC Tardis" - high performance computing physics simulations
 * RMIT "MicroTardis" - microscopy/microanalysis
 * [University of Queensland "Mirage" - microscopy/microanalysis](https://mirage.cmm.uq.edu.au)

### Filters
Filters extract metadata from ingested data files. If MyTardis "supports" a data file format, it means there is a filter for it.

A guide was written that explains how to implement filters for metadata extraction in MyTardis. The example used is a simple word count on uploaded text files. [Filter Guide (PDF)](https://dl.dropbox.com/u/172498/MSS-WritingFiltersforMyTardis.pdf)

 * Microscopy
   * FEI Quanta 200 (.tif)
   * FEI Nova NanoSEM 200 (.tif)
   * EDAX Genesis spectrum file (.spc)
   * Moran Scientific spectrum file (.spt)
   * Philips XL30 (.tif) - _under development as of January 2012_
   * [Hitachi S570](https://github.com/steveandroulakis/bioformatsimage-mytardis-filter) (dm3, bioformats)
   * [JEOL SEM](https://github.com/mytardis/mytardis/blob/master/tardis/tardis_portal/filters/jeolsem.py)
 * Structural Biology
   * [Diffraction Images](https://github.com/mytardis/mytardis/blob/master/tardis/tardis_portal/filters/diffractionimage.py)
 * Magnetoencephalography / EEG
   * Implementation of [MNE Python package](http://martinos.org/mne/mne-python.html), talk to Cyrus Keong @ VeRSI


### Features 
| **Feature** | **App** | **Version/fork** |
|:--|:--|:--
|**Experiment/dataset organisation**
|Create experiment and dataset manually | Core |
|**Access control**
|Group management, ACLs per experiment| Core
|Make experiment public within MyTardis | Core
|Publish to tardis.edu.au | ?
|Publish to Research Data Australia (RIF-CS) | Core, Mecat-AS, Monash-ANDS, HPCTardis
|Share token with external users | ?
|**Metadata**
|Define custom schemas | Core
|Apply filters to extract metadata | Core
|Microscopy filters| MicroTardis
|HPC physics filters | HPCTardis
|**Data preview**
|Image preview (.tif) | MicroTardis
|Spectrum graph (.spc) | MicroTardis
|**Harvest/ingest/transfer**
|Select files to ingest from staging area| Core |
|Upload file through browser| Core
|METS ingest (experiment) by web service| Core
|Dataset ingest by Atom | Atom
|Track status of ingest | Ruggedisation
|Track status of file transfer | Transfer
|Start file transfers through Virtual Beamline| AS
|Send email on successful/failed transfer|Transfer
|**Authentication**
|Localdb | Core
|LDAP | Core
|AAF | (todo)
|**Search**
|Basic per-field search | Core
|Single search box | Core (optional?)
|**Stats**
|Experiment and data counts | Core

### Apps
Tardis apps are native Django apps which provide chunks of functionality. This is how Tardis can cater to different disciplines, institutions or workflows without containing all the code for everyone in a single download.

* [[List of apps]]

### Ideas under development
 * [[Status reporting]]