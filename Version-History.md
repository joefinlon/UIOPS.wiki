## Version 3.2.1 (Mar 4, 2019)
This update fixes a couple of helper scripts in the minimal_working_example directory, and fixes a bug regarding how area-equivalent diameter SDs are computed.
* Updated a couple of helper scripts that weren’t executing properly from the last software update
* Updated README file w/ revised developer list and reference to CGAL dependency
* **sizeDist:** Fixed area-equivalent SD calculation

## Version 3.2 (Feb 13, 2019)
This update drastically reduces the size of netCDF files and contains bug fixes and enhancements.
* **read\_binary\_SPEC:** Compression of netCDF file variables
* **imgProc\_sm:** Compression of netCDF file variables
* **imgProc\_sm:** Added GCPEx-specific CIP time offset correction for many flights
* **imgProc\_sm:** GCPEx CIP corrupt record identification/removal now the default
* **imgProc\_sm:** Added computation of inter-arrival time for first particle in each CIP/PIP buffer
* **sizeDist:** Compression of netCDF file variables
* **sizeDist:** More robust detection of particles spanning multiple days
* **sizeDist:** Improved detection of first particle for each second of flight if corrupted particles are present
* **sizeDist:** Modified particle length/width precision for use in some Dmax definitions
* **sizeDist:** Improved detection of the end of particle-specific data
* **sizeDist:** Fixed data structure of 3 variables during netCDF export

## Version 3.1.2 (March 20, 2018)

* read_binary_DMT: Removed diagnostic routines that detected and attempted to correct corrupted particle slices
* Transferred most of the repository's documentation over to the wiki


## Version 3.1.1 (February 26, 2018)

* sizeDist: Added support for adjusting the TAS when NaN values are encountered

## Version 3.1 (February 09, 2018 | First numbered release)

* read_binary_PMS: Changed netCDF data types to save space and improve write times
* read_binary_PMS: Fixed rare instance where data was not saved to file
* read_binary_DMT: Changed netCDF data types to save space and improve write times
* imgProc_sm: Minor corrections to Fast2DC implementation from previous update
* imgProc_sm: Addresses handling of 2DS clock time when the TAS is a NaN value
* IntArrAnalysis: Added support for the Fast2DC probe
* IntArrAnalysis: Improved filename conventions for 2DS H and V channels
* IntArrAnalysis: Improved handling of time for 2D histogram plots
* sizeDist: Added support for the max TAS values w/ Fast2DC
* sizeDist: Added support for SOCRATES defaults; improved handling of inter-arrival times for Fast2DC
* sizeDist: Addresses rare issue w/ particle reacceptance at very end of flight
* sizeDist: Addresses issue where a flight data file spans multiple days but sampled particles do not

## January 05, 2018

* read_binary_PMS: Improved image filename creation if a directory is specified in the ‘outfilename’ input argument

## December 28, 2017

* imgProc_sm: Added support for Fast2DC probe (64 diode array)
* imgProc_sm: Moved iRectEllipse and iCalcAllDiodeStats to input parameters
* imgProc_sm: Added software preamble printed statements

## November 17, 2017

* sizeDist: Implemented user argument for handling how inter-arrival time thresholds are implemented
* sizeDist: Moved toggles for processing aspect ratio info and saving of info for rejected particles, inter-arrival times, and sample volume up to the user input arguments
* hhmmss2insec and insec2hhmmss: Changed ingested arguments to double precision to fix rare issue where "Error on sizing" message pops up when running _sizeDist_

## November 9, 2017

* imgProc_sm: Fixed PECAN-specific corrupt record identification that prevented code to run for other projects
* imgProc_sm: Romoved unnecessary 'else' statement immediately following the data integrity statement block
* imgProc_sm: Changed netCDF type for overload variable to work with the 2DC/2DP

## November 6, 2017

* imgProc_sm: Improved handling of image buffers when zero-image particles are detected
* imgProc_sm: Fixed millisec conversion and handling of millisec/microsec values > 1000
* imgProc_sm: Buffer overload times now saved for PMS platform data for subsequent sample volume correction in _sizeDist_
* sizeDist: Improved sample volume treatment for 2DC/2DP using the buffer overload time

## August 8, 2017

* imgProc_sm: Improved variable types when saving data to netCDF to allow up to 40% smaller file sizes!
* imgProc_sm: Improvements to handling corrupted records with CIP/PIP
sizeDist: Cleaned up some code and made minor code formatting changes
* Added a few example helper scripts to demonstrate how base UIOPS scripts are run (will be moved to separate 'Examples' folder in future)