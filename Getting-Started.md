# Getting Started

## Minimum Working Example

The UIOPS repository contains a sample dataset for you to test UIOPS on your system. Included are sample image files and helper scripts that allow the individual scripts to be executed. To save file space, the first step in processing (read_binary_*) is skipped. Output files and plots are saved to a 'files' directory that is created within the downloaded repository. To run this example execute the following scripts below within the minimum_working_example/ directory.

run_imgProc_Munich  
run_intArrAnalysis_Munich (only analyzes 2DS inter-arrival times)  
run_sizeDist_Munich  
run_sdPlots_Munich  

## Reading Binary Files

UIOPS contains separate scripts to decompress the binary file for different probe types. Each variant contains the same inputs and outputs, and are included below. The image buffer, denoted by the data variable in the output (image) file, is saved as a double representation as follows: # image blocks (4 for PMS probes; 8 for other probes) by the # of slices (512 for PMS probes; 1700 for other probes). Each image block can later be decoded using an 8-bit representation (16-bit for SPEC probes) to represent each diode in the slice as a binary string (e.g., 16 x 8 = 128 diodes for SPEC probes).  

**read_binary_SPEC(** inFilename [string], outFilename [string] **)**  
**read_binary_DMT(** inFilename [string], outFilename [string] **)**  
**read_binary_PMS(** inFilename [string], outFilename [string] **)**  
**read_binary_SEA(** inFilename [string], outFilename [string] **)** [**NOTE:** Ensure that the tags contained in your .sea file match the ones in this script]  

## Processing Individual Particles

The _imgProc_sm_ script parses an image record to compute various size, morphological, and diagnistic properites for individual particles.  

**imgProc_sm(** inFilename [string], outFilename [string], probeName [string], nthDataChunk [num], frameChunkSize [num], projectName [string], iRectEllipse [num], iCalcAllDiodeStats [num], flightFilename [optional string] **)**  
**inFilename:** netCDF file generated from read_binary_* script  
**probeName:** "2DS", "HVPS", "CIP", "PIP", "2DC", "2DP", "Fast2DC"  
**nthDataChunk:** If not running in parallel set this value to 1; if running in parallel set up a parfor loop with this variable changing within the parallel loop  
**frameChunkSize:** Maximum # of image records to process for each output file created  
**projectName:** Insert an empty string if you haven't added modified probe presets specific to a field project  
**iRectEllipse:** 0 - Do not process rectangle/ellipse fit dimensions; 1 - Process this info  
**iCalcAllDiodeStats:** 0 - Do not save diode stats for every particle (large files); 1 - Save  
**flightFilename:** Only needed for SPEC probes; requires netCDF file with variables *Time* (numbers formatted in HHMMSS, with a value of zero denoting 00 UTC) and *TAS* (true airspeed in m/s)  

## Analyzing Inter-arrival Times

The _IntArrAnalysis_ script fits the inter-arrival times of a population of particles to a bimodal distribution following Field et al. (2006). Thresholds are applied based on (1) the minimum frequency in the (1) fit and (2) histogram between the peaks of both modes.  

**intArrAnalysis(** inFilename [string], fileDirectory [string], probeName [string], runAnalysis [num], date [string], numChunks [num], nthDataChunk [optional num] **)**  
**inFilename:** File path of PBP data file  
**fileDirectory:** Directory path to save data and plots  
**probeName:** "2DS", "HVPS", "CIP", "PIP", "2DC", "2DP"  
**runAnalysis:** 1 runs bimodal fit analysis; 0 only plots histograms of inter-arrival times   
**date:** Start date of flight [YYYYMMDD]   
**numChunks:** If not running in parallel set this value to 1; if running in parallel assign the number of parallel jobs to run (maximum of 12 for some computing clusters)  
**nthDataChunk:** If not running in parallel then skip this input; if running in parallel set up a parfor loop with this variable changing within the parallel loop  

## Creating Size Distributions

The _sizeDist_ script generates size distributions of number N, mass M, area A, area ratio, aspect ratio, etc. as well as multiple bulk variables for a given probe. The size bins in which to partition particles can be set to the probe's original diode resolution or a defined array with varying bin widths at the beginning of the script. This and other presets can be fine-tuned in the beginning by adding a project name to the project case clause.  

**sizeDist(** inFilename [string], outFilename [string], tas [array], flightTime [array], probeName [string], sizeMethod [num], saMethod [num], pressure [array], temperature [array], iaThreshType [num], createAspectRatio [num], saveBadParticles [num], saveIAandSV [num], projectName [string], date [string], iaThreshFilename [optional string] **)**  
**inFilename:** File path of PBP data file  
**outFilename:** Filename to save size distribution data  
**tas:** True air speed loaded as an array (e.g., within a helper script) [m/s]  
**flightTime:** Aircraft time loaded as an array (e.g., within a helper script) [HHMMSS]  
**probeName:** "2DS", "HVPS", "CIP", "PIP", "Fast2DC", "2DC", "2DP"  
**sizeMethod:** 1 (Lx), 2 (Ly), 3 (mean(Lx,Ly)), 4 (hypotenuse(Lx,Ly)), 5 (max(Lx,Ly)), 6 (D of minimum enclosing circle)  
**saMethod:** 0 (center-in), 1 (entire-in), 2 (Heymsfield & Parrish (1978) correction)  
**pressure:** Aircraft pressure loaded as an array (e.g., within a helper script) [hPa]  
**temperature:** Aircraft temperature loaded as an array (e.g., within a helper script) [deg C]  
**iaThreshType:** 0: Campaign/probe default; 1: Time-dependent; 2: Spiral-dependent  
**createAspectRatio:** 0: Do not process aspect ratio info; 1: Process this info  
**saveBadParticles:** 0: Do not save info on rejected particles, inc. PSDs; 1: Save info  
**saveIAandSV:** 0: Do not save info on inter-arrival time and sample volume, inc. PSDs; 1: Save info  
**projectName:** If project-specific presets are not used then supply an empty string  
**date:** Start date of flight [HHMMSS]  
**iaThreshFilename:** Filename for inter-arrival time threshold data (length must equal the # of particles; only needed if you're using a time-varying threshold)  

For more information on the variables created from these core scripts or on the processing techniques used, see the Output Data page
