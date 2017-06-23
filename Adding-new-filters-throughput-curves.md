Starting from Beagle version 0.15.x we implemented new classes to deal with the I/O of photometric catalogue and of filters throughput curves, as well as for the convolution of template SEDs with filter curves.

The new API is less error-prone, since we dropped the usage of indices to associate photometric filters to the corresponding curves. Below we report some examples to create a filters throughputs file with the new FITS format required by Beagle, and to add new filters to an existing FITS file. All the scripts and example files are available from the [BEAGLE-general/filters](https://github.com/jacopo-chevallard/BEAGLE-general/tree/master/filters) folder.

* to convert a GALAXEV (Bruzual & Charlot) filter file into the new FITS format required by Beagle you can use the Python script [ASCII_filters_to_FITS.py](https://github.com/jacopo-chevallard/BEAGLE-general/blob/33150d6771303bc8dbe777589b12e8851a590501/filters/ASCII_filters_to_FITS.py). You can test the usage using as input the [photometric_filters_test.dat](https://github.com/jacopo-chevallard/BEAGLE-general/blob/33150d6771303bc8dbe777589b12e8851a590501/filters/photometric_filters_test.dat) file
  ```
  ./ASCII_filters_to_FITS.py -i photometric_filters.dat test.fits
  ```
  which will create a new ``test.fits`` file that can be read by Beagle.

* to convert an EAZY filter file into the new FITS format required by Beagle you can use the Python script [EAZY_filters_to_FITS.py](https://github.com/jacopo-chevallard/BEAGLE-general/blob/33150d6771303bc8dbe777589b12e8851a590501/filters/EAZY_filters_to_FITS.py). You can test the usage using as input the [EAZY_FILTERS.RES](https://github.com/jacopo-chevallard/BEAGLE-general/blob/33150d6771303bc8dbe777589b12e8851a590501/filters/EAZY_FILTERS.RES) file (which has been dowloaded from Gabe Brammer/EAZY [GitHub repo](https://github.com/gbrammer/eazy-photoz/tree/master/filters), SHA 25ef59740d78599457401c21e3e0fde77c864878)   
  ```
  ./EAZY_filters_to_FITS.py -i EAZY_FILTERS.RES -o test.fits
  ```
  which will create a new ``test.fits`` file that can be read by Beagle.

* to add new filter curves from an existing Beagle-readable FITS file you can use the script [add_filters_to_FITS.py](https://github.com/jacopo-chevallard/BEAGLE-general/blob/33150d6771303bc8dbe777589b12e8851a590501/filters/add_filters_to_FITS.py), and you can test it by adding the example file [single_filter.dat](https://github.com/jacopo-chevallard/BEAGLE-general/blob/bad30e5a82050f5d8ddcc6aa46f6bfef82d60d98/filters/single_filter.dat)  
  ```
  ./add_filters_to_FITS.py --filter single_filter.dat --fits test.fits
  ```
  which will to the previously created ``test.fits`` file the new filter contained in the ``single_filter.dat`` file.