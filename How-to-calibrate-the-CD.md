## Sorting the data

Run the code and add the `-cdcal` flag, which will produce a single output file containing a series of 2D histograms for each and every *pixel* of the CD detector, i.e. a single n-side strip versus a single p-side strip. Use `-o <filename.root>` to set the output filename. Each pixel is labelled by which CD you are using (0 for forwards, 1 for backwards), the quadrant (0-3) and both the p-side (0-15) and n-side (0-23) strip IDs. There are 3 histograms per pixel:
* calibrated p-side energy versus the calibrated n-side energy - `cd_pen_nen`
* calibrated p-side energy versus the raw n-side ADC value - `cd_pen_nQ`
* raw p-side ADC value versus the calibrated n-side energy - `cd_pQ_nen`

It is recommended to use an `EventWindow` value of around 300 ns in the [settings file](SettingsFile) to optimise the identification of coincident hits in the CD. It is not necessary for this to be larger, for example the default value is 3 µs, since we are not trying to correlate multiple different detector types or across crates/DAQs.

For this, any and all data can be used at the same time, as long as they are from the same experimental period with the same preamp configuration and DAQ parameters. This means you can, and probably should, some data from different beam and target combinations to improve the sensitivity of the method.


## Obtaining a relative calibration of all strips

In this next part, we need Nigel's magic... Stay tuned!



## Scaling to an absolute calibration

First use [kinsim4](https://github.com/lpgaff/kinsim) to simulate the kinematics. This code takes into account all possible effects on the energy and angle of the scattered particles, both in the beam/target interaction and in the CD (geometry and dead layers) and should be a fair representation of the spectrum shape for each strip of the CD. One outstanding effect that needs to be included is the pulse-height deficit; maybe there is a keen student who would like to work on this :-)

Choose a p-side strip of your detector that has a good energy resolution and doesn't suffer issues such as radiation damage. You need one for each quadrant, but it doesn't need to be the same strip each time, although it generally makes your life easier if it is. Take the corresponding strip from the output of your `kinsim4` simulation and match the peaks. Calculate the correction factors to the gain and offset parameters for this strip required to make an absolute calibration, then use these same factors to scale all other gain and offset values on the same quadrant.