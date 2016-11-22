Filters extract metadata from ingested data files.
By adding relevant filters, MyTardis can support a range of file 
formats and other file characteristics. 

More information about setting up filters can be found here:
http://mytardis.readthedocs.io/en/develop/admin/filters.html

Here is a list of filters you can use in MyTardis.

 * For Microscopy, the Bioformats filter <https://github.com/keithschulze/mytardisbf>
   * FEI Quanta 200 (.tif)
   * FEI Nova NanoSEM 200 (.tif)
   * EDAX Genesis spectrum file (.spc)
   * Moran Scientific spectrum file (.spt)
   * Philips XL30 (.tif) - _under development as of January 2012_
   * Hitachi S570 (dm3)
   * [JEOL SEM](https://github.com/mytardis/mytardis/blob/master/tardis/tardis_portal/filters/jeolsem.py)
 * Structural Biology
   * [Diffraction Images](https://github.com/mytardis/mytardis/blob/master/tardis/tardis_portal/filters/diffractionimage.py)
 * Magnetoencephalography / EEG
   * Implementation of [MNE Python package](http://martinos.org/mne/mne-python.html), talk to Cyrus Keong @ VeRSI

Feel free to add to this list or edit it
