### How to add new filters

The procedure for adding filters for use in BEAGLE is similar to that employed in the galaxev code (see documentation [here](http://www.bruzual.org/bc03/doc/bc03.pdf), Section 3.4).

Essentially, one adds the filter profiles to the end of the ``filterfrm.res`` file, with the beginning of the filter profile indicated by a line logging the filter:
```
# HST F435W
```
and the transmission profile following this in two columns - the wavelength in Å in the first column and response function in second column.

**IMPORTANT NOTE: you must add filter profiles at the of the ``filterfrm.res`` file provided in this repository, and NOT create a new ``filterfrm.res`` file** (the reason is that ``beagle`` expects to find certain filters at given locations in the file). 

For the Docker distribution of BEAGLE, one must compile the ``add_filters`` program (found in ``filters/src`` in this repo) to add new filters using the following command:

```
GCC:

gfortran --fixed-line-length-none -o add_filters trapz1.f add_filters.f

IFORT:

ifort -fixed -extend-source -o add_filters trapz1.f add_filters.f
```

You should then copy the executable in ``filters``, at which point you can run the ``build_filterbin`` script to aconvert the ``filterfrm.res`` ASCII file containing the filter transmission functions to the binary ``FILTERBIN.RES`` file. This will also create a new ``filterbin.log`` file from which you can easily red the correspondence between filter name and index.

### Important notes

* The (plain ASCII) ``filterfrm.res`` file can contain the definition of up to 500 different filters throughputs (from commit [bfb6d41](https://github.com/jacopo-chevallard/BEAGLE-general/commit/bfb6d41aa30bcba1fc5ef210bddc1726daa976e3) on, it requires Beagle version > 0.5.6), and the file can contain, at maximum, 200K lines.

* The number of points in the filter transmission functions has a big impact on the computational speed of BEAGLE. In many occasions (e.g. HST filters used in UVUDF) the filter transmission functions show "tails" of hundreds (or thousands) of wavelength bins for which the transmission is practically zero (this is because the transmission functions are given on a fixed lambda scale, independent on the actual filter shape). In these cases, you should trim appropriately the transmission functions when they reach (almost) zero. 

 In other situations, you may want to run the ``resample_filters.py`` routine to actually change the maximum number of wavelength points over which the transmission functions are given. This routine will read the ``filterfrm.res`` ASCII file, resample (interpolate) the filters so that they contain a maximum of 400 points (by default), and create a new ``filterfrm.res`` file (the original file will be renamed to ``filterfrm_fully_sampled.res``).