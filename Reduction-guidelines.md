# Reduction instructions

### 1. Spec.py & Header setup

#### 1.1 Spec.py setup:

The initial setup of spec.py involves importing the reduction routines from spectroscopic_routines.py, and specifying whether you would like to run the pipeline and apply flux calibration in which case you will have:

```python

from spectroscopic_routines import *

run_pipeline = True
apply_flux_cal = True

``` 

Alternatively, if you would like to construct master calibration frames you will have:

```python

from spectroscopic_routines import *

run_pipeline = False
apply_flux_cal = False

``` 

Typically telescopes will have a particular format for their output files, and they will all have the same prefix or if you have a spectrum with a particular prefix you will set it here.  

```python

raw_files_prefix = 'a'

``` 


The script will only consider files with this prefix.  Any 2D spectrum has a spatial axis, and a dispersion (wavelength axis).  The spatial axis is a result of seeing, while the dispersion axis is the axis along which your spectrum will be dispersed in wavelength space. For the case below the spatial axis is 1 (y-axis).  If it was along the x-axis it will be set to 0.

```python

spatial_axis = 1

``` 

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/axis.png)

Your wavelength axis can be inverted with respect to your CCD pixels i.e:

- first pixel = longest wavelength
- last pixel = shortest wavelength

If this is the case set:

```python

flip_wave_axis = True

``` 

#### 1.2 Header setup:

The pipeline will extract the relevant information from the image headers.  For it to work successfully you need to identify the identifying keywords, i.e the left column in the headers.  The keywords are:

* Grating keyword: Identifies which grating is used
* Identifying keyword: Identifies the type of exposure (e.g science / flat / arc / bias)
* Exposure time keyword:  The keyword identifying the exposure time
* Gain keyword:  This can be either a keyword identifying the gain or a float value for the gain.
* Readnoise keyword:  This can be either a keyword identifying the readnoise or a float value for the readnoise.

The **science keyword** is the only keyword that is not for the left column in the header.  Instead, it refers to the right column and identifies the science images/spectra.  Hence a spectrum is identified when:

**_Identifying keyword == Science keyword_**


For SpUpNIC (SAAO 1.9 m) the header setup in spec.py looks like this:

```python

grating_keyword = 'GRATING'

identifying_keyword = 'EXPTYPE' # identify science / flat / etc
exp_time_keyword = 'EXPTIME'
science_keyword = 'SCIENCE'
object_keyword = 'OBJECT'
gain_keyword = 'GAINVAL'
readnoise_keyword = 'NOISEADU'

```



### 2.  Preprocessing

If you would like to apply calibration you can:
  * Trim
  * Produce master flat
  * Produce master bias


#### 2.1 Trimming 

Remember that you have to define a single set of trimming parameters for all your spectra and calibration images.  Open a spectrum, and identify usable region:

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/trim_sec.png)

Note that the scale was adjusted to highlight the usable portion of the 2D spectrum.

To trim the images and construct master flat and bias set the following in spec.py:

```python
from spectroscopic_routines import *

run_pipeline = False
apply_flux_cal = False

raw_files_prefix = 'a'

grating = 'gr7'
grating_keyword = 'GRATING'

identifying_keyword = 'EXPTYPE' # identify science / flat / etc
exp_time_keyword = 'EXPTIME'
science_keyword = 'SCIENCE'
object_keyword = 'OBJECT'
gain_keyword = 'GAINVAL'
readnoise_keyword = 'NOISEADU'

spatial_axis = 1
flip_wave_axis = True


#############################
#### Trimming Parameters ####
#############################

Trim = True  
xmin = 7
xmax = 1980
ymin = 36
ymax = 98
Trim_file_prefix = None
Trim_ouput_prefix = 't'

#############################
## Master Bias Parameters ###
#############################

construct_bias = True
bias_keyword = 'BIAS'
bias_files_prefix = 't'
bias_output = 'Bias.fits'

#############################
## Master Flat Parameters ###
#############################

construct_flat = True
flat_keyword = 'FLAT' 
flat_files_prefix = 't'
flat_exp_time = 4.0
masterbias = 'Bias.fits'
flat_mode = 'spline'
flat_response = True
flat_display = False
flat_output = 'Flat.fits'

```

**Expected output files:**

- [x] Trimmed fits images with prefix as defined (default prefix: t)
- [x] Master bias
- [x] Master Flat


### 3.  Processing

#### 3.1 Calibratio setup

If you want to apply calibrations (i.e Flat, Bias, and cosmic ray removal) as well as extract the spectra adapt spec.py.  **The calibration will take place only when run_pipeline = True.**

Note that these keywords change from the previous snippet:
* run_pipeline = True
* apply_flux_cal = True
* construct_bias = False
* construct_flat = False


```python
from spectroscopic_routines import *

run_pipeline = True
apply_flux_cal = True

raw_files_prefix = 'a'

grating = 'gr7'
grating_keyword = 'GRATING'

identifying_keyword = 'EXPTYPE' # identify science / flat / etc
exp_time_keyword = 'EXPTIME'
science_keyword = 'SCIENCE'
object_keyword='OBJECT'
gain_keyword = 'GAINVAL'
readnoise_keyword = 'NOISEADU'

spatial_axis = 1
flip_wave_axis = True


#############################
#### Trimming Parameters ####
#############################

Trim = True  
xmin = 7
xmax = 1980
ymin = 36
ymax = 98
Trim_file_prefix = None
Trim_ouput_prefix = 't'

#############################
## Master Bias Parameters ###
#############################

construct_bias = False
bias_keyword = 'BIAS'
bias_files_prefix = 't'
bias_output = 'Bias.fits'

#############################
## Master Flat Parameters ###
#############################

construct_flat = False
flat_keyword = 'FLAT' 
flat_files_prefix = 't'
flat_exp_time = 4.0
masterbias = 'Bias.fits'
flat_mode = 'spline'
flat_response = True
flat_display = False
flat_output = 'Flat.fits'

################################
#### Calibration Parameters ####
################################

apply_call = True
files_prefix = None
cal_file_prefix = 't'
masterbias = 'Bias.fits'
masterflat = 'Flat.fits'
cosmicray_removal = True
contrast = 6
cr_threshold = 8
neighbor_threshold = 5
error = None
mask = None
background = None
maxiter = 4
border_mode = 'mirror'

```

**Possible output files:**

- [x] Flat and bias corrected fits files (default prefix: fb) 
- [x] Cosmic ray removed, flat and bias corrected fits files (default prefix: cfb) 
- [x] Cosmic ray removed fits files (default prefix: c) 

#### 3.2 Trace setup

To extract the spectra you have to identify the initial (y0_trace) and final (yf_trace) pixel value of the trace.  To exclude other traces on the CCD you have to set the tolerance within which the code will search for trace points.  The tolerance is set in number of pixels.  You can also set the trace width (trace_width) in pixels.  If you set **trace_width = None** it will take the FWHM of the trace.  Another parameter to set is the polynomial order for the trace fitting (poly_order).

The trace is determined for a number of projections (nsteps) along the spatial axis.  To each projection, a gaussian will be fitted to determine its centre (left panel).  A polynomial will then be fit to all the gaussian centres to trace the spectrum (right panel):

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_cfbta2781049_trace_fit.png)

Code snippet from spec.py for trace setup:

```python

################################
###### Trace Parameters ########
################################

y0_trace = 27
yf_trace = 33
manual_trace = False
manual_poly_order = 3
manual_x = [0,500,1175,1976]
manual_y = [22.1,23.87,26.13,27.42]
tolerance = 2
trace_width = None
poly_order = 4
fmask = (1,) 
nsteps = 50
recenter = True 
prevtrace = (0,)
bigbox = 15 
Saxis = spatial_axis
display_trace = False

```

If the spectrum was traced correctly, you will see the spectrum trace highlighted in blue, and the region within which the spectrum will be extracted is within the black lines:

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_cfbta2781049_trace_fit2D.png)

**Possible output files:**

- [x] Image displaying 2D spectrum (targetname_filename_trace_region.png)
- [x] Plot displaying trace profile and fitted trace centres (targetname_filename_trace_fit2D.png) 
- [x] Image displaying 2D traced spectrum (targetname_filename_trace_region.png) 

#### 3.3 Extraction setup

The code will automatically attempt an optimal extraction.  It may not succeed if an adequate sky model could not be constructed.  It usually fails when there are multiple traces on the CCD or if there is an extremely bright trace.

The code will always produce a summed 1D spectrum.  For this you can set where to start the sky modelling (skysep).  Skysep sets the number of pixels away from the trace.  You can also set the skywidth in pixels, and the polynomial order to be fitted (skydeg).

```python

################################
## Optimal Extract Parameters ##
################################

display_optimal = False

################################
##### Apextract Parameters #####
################################

apwidth = None
skysep = 4
skywidth = 6
skydeg = 1
coaddN = 1
display_apextract = False

```

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_cfbta2781049_Initial_1D_spectrum.png)

**Possible output files:**

- [x] Plot displaying extracted (non-wavelength calibrated) 1D spectrum and SNR spectrum (targetname_filename_Initial_1D_spectrum.png)

#### 3.4 Wavelength solution

By default spec.py assumes the ARC spectrum is the file preceding (by file number) the science spectrum.  This can be changed.

For the wavelength solution, you have to provide the following files ([see example files](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/)):
* Reference ARC spectrum (reference_spec): has two columns (wavelength & counts)
* Line list (line_list):  Contains lines in arc (wavelength & line ID)
* Parameter file (parameter_file):  If available contains rough columns to wavelength mapping of a few lines (~5)

**If you do not have a parameter file:**

If it is the first spectrum you may not have a parameter file, you can generate one while viewing the arc.  For this set **view_arc = True**.  This will allow you to inspect the arc interactively and identify a few lines.  At the end of this routine, it will generate a paramter_file you can use for the remaining spectra.

**If you have a parameter file:**

If you have a parameter file you can set **view_arc = False**.  This will automatically apply the wavelength solution based on your parameter file.

It is also important to set the wavelength range (wave_min & wave_max).  If the ARC was fitted successfully it will trace the reference spectrum:

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_ta2781048_traced_arc.png)

Here is the code snippet from spec.py for the wavelength solution.  The example reference spectrum, line list, and parameter file is in the [example](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/) directory. 

```Python

##########################################
##### Wavelength Solution Parameters #####
##########################################

reference_spec = 'ref_cuar_gr7_162.dat'
line_list = 'line_list.dat'
wave_min = 3500 
wave_max = 8500 
prominence = 400 
order = 3
parameter_file = 'parameters_new'
view_arc = False
display_wave = False

```

This portion of the script also applies the wavelength solution to the extracted 1D spectra:

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_a2781049_reduced_spectrum.png)

**Possible output files:**

- [x] Plot displaying extracted 1D spectrum (targetname_filename_reduced_spectrum.png)
- [x] Ascii file containing extracted 1D spectrum (targetname_filename_reduced.dat)
- [x] Plot showing traced, wavelength calibrated ARC spectrum (targetname_filename_traced_arc.png)
- [x] Plot showing fitted ARC residuals (targetname_filename_wavelength_sol.png)

#### 3.5 Flux calibration

If you have a spectroscopic standard spectrum within the directory, the script will automatically identify it, if it was previously defined.  The following standards are included in the script, but more can be added:

* LTT3218
* EG21
* LTT377
* CD-32-9927
* LTT7379

To run flux calibration set **apply_flux_cal = True**.  Currently, the flux calibration uses the **summed spectrum**.

![Alt text](https://github.com/NaomiTitus/Titus_Saures_Rex_Spectroscopic_Routines/blob/master/example/AT_2021sqg_a2781049_fluxcal.png)

**Possible output files:**

- [x] Plot displaying flux calibrated 1D spectrum (targetname_filename_fluxcal.png)
- [x] Ascii file for flux calibrated 1D spectrum (targetname_filename_fluxcal.dat)
- [x] Plot showing flux calibration response of standard (standardname_fluxcal_response.png)

#### 3.6 Run spec.py

The final lines of spec.py call the routines from spectroscopic_routines.py and apply all the parameters you have set.  Once these parameters have been set you can run spec.py and it will extract all the spectra in the directory. 

Spec.py can/should be adapted to suit your spectra.  Typically you can setup one spec.py file for each grating setup



