## Adding filters to FILTERBIN.RES

The procedure for adding filters for use in BEAGLE is similar to that employed in the galaxev code (see documentation [here](http://www.bruzual.org/bc03/doc/bc03.pdf), Section 3.4).

Essentially, one adds the filter profiles to the end of the filterfrm.res with the beginning of the filter profile indicated by a line logging the filter:
```
# HST F435W
```
and the transmission profile following this in two columns - the wavelength in Å in the first column and response function in second column.

For the Docker distribution of BEAGLE, one must compile the relevant programs (found in filters/src in this repo) to add new filters using the following command:

```
GCC:

gfortran -ffixed-line-length-none -o add_filters trapz1.f add_filters.f

IFORT:

ifort -fixed -extend-source -o add_filters trapz1.f add_filters.f
```

At which point you can run bin_filterbin from within the directory containing your filterfrm.res file.  This will then add the newly added filter profiles to the binary FILTERBIN.RES file and add the label to the filterbin.log file in the filters/ directory.
