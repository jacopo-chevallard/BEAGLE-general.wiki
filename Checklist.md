- Are you using your own filter throughput curves?
  - [ ] Can you **trim** them, removing the wavelength bins corresponding to negative, zero, and close-to-zero throughput? (e.g. HST curves) This will significantly accelerate the computations!
  - [ ] Can you **resample** them to a lower resolution? Usually a few hundreds wavelength bins per filter are enough, and this will also significantly accelerate the computations!

- Is the spectral resolution of your data higher than the model resolution? If yes, you should **downgrade** the resolution of your data to the model resolution below (e.g. COS spectra)! The table below refers to the new CB16 models, for older models (e.g. BC03) refer to the relevant papers.

| Wl range (ang) | FWHM (ang) |
| :----------: | :-------: |
| 5.6 - 911 | 2.0|
| 911 - 3540.5 | 1.0|
|  3540.5 - 7351 | 2.5|
| 7351 - 8750 | 3.0|
| 8750 - end | variable|



