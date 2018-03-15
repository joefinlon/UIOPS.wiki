## Helper Scripts

These programs provide a template to execute the core scripts within UIOOPS. Most can be modified to your use case, including processing techniques to activate when generating size distributions. See the minimal_working_example/ directory and associated [documentation](https://github.com/joefinlon/UIOPS/wiki/Getting-Started#minimum-working-example) for additional example scripts and to run a sample dataset on your system.  

**runImgProc.m:** Function to set variables to run imgProc_sm.m  
**runSizeDistPECAN.m:** Example function to do size distribution  

## Core Scripts

<dl><dt><b>read_binary.m:</b> Wrapper function for the following probes/platforms</dt>
<dd><b>read_binary_SPEC.m:</b> Converts SPEC raw data to netCDF format</dd>
<dd><b>read_binary_PMS.m:</b> Converts PMS data to netCDF format</dd>
<dd><b>read_binary_SEA.m:</b> Converts SEA raw data to netCDF format</dd>
<dd><b>read_binary_DMT.m:</b> Converts DMT raw data to netCDF format</dd></dl>

**imgProc_sm.m:** Generates particle-by-particle (PbP) parameters from an image netCDF file using shared-memory parallelization  
**IntArrAnalysis.m:** Determines the inter-arrival time threshold for populations of predefined particle count  
**sizeDist.m:** Generates size distributions  

## Helper Scripts

These scripts serve as external subroutines to the core scripts listed above, and are called during data processing.  

**calculate_reject_unified.m:** Determines the reason particles are rejected (or contains separate flag if not rejected)  
**calc_sa_randombins.m:** Calculates probe sample area of particle as a function of Dmax  
**CGAL_RecSize.mexa64:** Calculates minimum rectangle around particle using the CGAL library ([https://www.cgal.org/](https://www.cgal.org/))  
**CGAL_EllipseSize.mexa64:** Calculates minimum ellipse around particle using the CGAL library  
**dropsize.m:** Generates Dmax for particle using different definitions  
**holroyd.m:** Runs automated habit identification scheme of Holroyd (1987) on particle  
**lwc_calc.m:** Calculates liquid water content from a size distribution  
**single_area.m:** Calculates the area of a paricle using the A-D relationship from [Mitchell (1996)](https://journals.ametsoc.org/doi/abs/10.1175/1520-0469%281996%29053%3C1710%3AUOMAAD%3E2.0.CO%3B2) (used in calculation of particle fallspeed)  
**single_mass.m:** Calculates the mass of a single particle  
**single_vt.m:** Calculates the particle fallspeed of a single particle  

## Deprecated Scripts

Scripts related to plotting of particle image data do not support some OAPs and has not been supported for some time. Please visit [http://www.github.com/joefinlon/HydroViewer](http://www.github.com/joefinlon/HydroViewer) for a more functional package to view image data processed by UIOOPS. The below scripts will be removed from the repository in a future release.  

**Imageview.m:** Views the image file  
**ImgView.m:** Code for the ImgView program  
**ImgView.fig:** ImgView program