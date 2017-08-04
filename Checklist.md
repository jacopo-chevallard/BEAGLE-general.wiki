
- Are you using your own filter throughput curves?
  - [ ] Can you trim them, removing the wavelength bins corresponding to negative, zero, and close-to-zero throughput? (e.g. HST curves) This will significantly accelerate the computations!
  - [ ] Can you resample them to a lower resolution? Usually a few hundreds wavelength bins per filter are enough, and this will also significantly accelerate the computations!