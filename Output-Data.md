## Output Variables

### Particle-by-Particle (PbP) Variables

Variables outputted from _imgProc_sm_ are saved with a combination of dimensions: time (variable based on # of particles sampled), position (length of 2), and diode count (# probe photodiodes). Global attributes of the software used, institution name, time of file creation, project dataset, image file source path, probe type, and active optional parameters are outlined in the file's metadata.  

**Date:** Date of image record in which the particle resides [dimensions: time; units: YYYYMMDD]  
**Time:** Time (UTC) of image record in which the particle resides [dimensions: time; units: HHMMSS]  
**msec:** Sub-second time of image record in which the particle resides [dimensions: time; units: ms]  
**Time_in_seconds:** Time since probe was activated [dimensions: time; units: s]  
**SliceCount:** Number of slices containing particle [SPEC/DMT only; dimensions: time]  
**DMT_DOF_SPEC_OVERLOAD:** Flag denoting out-of-focus (DMT) or overloaded (SPEC) particles. Overload time for each particle (PMS) in encompassing record. [dimensions: time; units (PMS): ms]  
**Particle_number_all:** Index of particle in 2-D buffer [SPEC/DMT only; dimensions: time]  
**position:** Slice within image record where particle is first/last sampled [dimensions: position x time]  
**particle_time:** Particle time (not available for 2DS/HVPS) [dimensions: time; units: HHMMSS]  
**particle_millisec:** Sub-second particle time (not available for 2DS/HVPS) [dimensions: time; units: ms]  
**particle_microsec:** Sub-second particle time [dimensions: time; units: microsec (DMT/PMS), unitless clock count (SPEC)]  
**parent_rec_num:** Index of image record in which the particle resides [dimensions: time]  
**particle_num:** Particle index within current image record [dimensions: time]  
**image_length:** Particle length in time direction using # photodiodes [dimensions: time]  
**image_width:** Particle length in photodiode direction using # photodiodes [dimensions: time]  
**image_area:** Projected area using the # shadowed photodiodes [dimensions: time]  
**image_longest_y:** Longest vertically-oriented chord through particle in time direction [dimensions: time]  
**image_max_top_edge_touching:** Maximum # of times the top diode is shadowed in succession [dimensions: time]  
**image_max_bottom_edge_touching:** Maximum # of times the bottom diode is shadowed in succession [dimensions: time]  
**image_touching_edge:** 0 denotes image entirely in array; 1 denotes image touching edge [dimensions: time]  
**image_auto_reject:** ASCII reject code ("0" or 48: accepted; "a" or 97: aspect ratio > 6; "t" or 116: aspect ratio > 5 + image touching edge; "p" or 112: < 25% shadowed diodes in rectangle encompassing particle; "h" or 104 or 72 or 117: hollow particle; "s" or 115: split image; "z" or 122: zero area image; "f" or 102: zero area image) [dimensions: time]  
**image_hollow:** 0 denotes not hollow; 1 denotes a hollow image [dimensions: time]  
**image_center_in:** 0 denotes center of particle outside array; 1 denotes center is inside [dimensions: time]  
**image_axis_ratio:** Ratio between maximum vertical length and maximum horizontal length [dimensions: time]  
**image_diam_circle_fit [LEGACY]:** Dmax following Heymsfield & Parrish (1978) [dimensions: time; units: mm]  
**image_diam_horiz_chord [LEGACY]:** Dmax from # slices+1; best for sideways-looking probes [dimensions: time; units: mm]  
**image_diam_horiz_chord_corr [LEGACY]:** Dmax from # slices+1, with Korolev (2007) correction applied to hollow spherical particles [dimensions: time; units: mm]  
**image_diam_following_bamex_code [LEGACY]:** Dmax from maximum length chord through the particle [dimensions: time; units: mm]  
**image_diam_vert_chord [LEGACY]:** Dmax from maximum length in photodiode direction; best for sideways-looking probes [dimensions: time; units: mm]  
**image_diam_minR:** Dmax of smallest circle enclosing the particle [dimensions: time; units: mm]  
**image_diam_AreaR:** Area equivalent diameter [dimensions: time; units: mm]  
**image_perimeter:** Perimeter following the particle boundary [dimensions: time; units: mm]  
**percent_shadow_area:** Ratio between the projected area and L\*W [dimensions: time; units: %]  
**edge_at_max_hole:** # diodes between edges of the particle for the slice containing the largest gap inside the particle [dimensions: time]  
**max_hole_diameter:** Diameter of the largest hole inside the particle [dimensions: time]  
**part_z:** Particle depth in object plane calculated via lookup table [dimensions: time]  
**size_factor:** Dmax reduction factor folowing Korolev (2007) correction [dimensions: time]  
**holroyd_habit:** ASCII habit code following the Holroyd (1987) algorithm ("M" or 77: zero image; "C" or 67: center-out image; "t" or 116: tiny; "o" or 111: oriented; "l" or 108: linear; "a" or 97: aggregate; "g" or 103: graupel; "s" or 115: sphere; "h" or 104: hexagonal; "i" or 105: irregular; "d" or 100: dendrite) [dimensions: time]  
**fine_detail_ratio [NEW]:** Perim*Diam/Area following Holroyd (1987) [dimensions: time]  
**area_hole_ratio:** Ratio between the projected area and the area of hole inside particle [dimensions: time]  
**inter_arrival:** Inter-arrival time between particles (use diff(time_in_seconds) for all except 2DC/2DP)[dimensions: time; units: s]  
**bin_stats:** # times specified photodiode is shadowed for particles in this file [dimensions: diode count]  
**image_bin_stats:** # times specified photodiode is shadowed for each particle [dimensions: diode count x time]  

### Inter-arrival Time (IAT) Threshold Variables

**Threshold Values from Output .mat File**  
**threshold:** 2 * Inter-arrival value from peak in smaller inter-arrival mode  
**threshold_ak:** Inter-arrival value from minimum histogram frequency between both mode peaks [**NOTE:** this threshold is used as the value to accept/reject particles if shattering option is turned on in _sizeDist_]  
**threshold_ww:** Inter-arrival value from minimum fit frequency between both mode peaks  

**Threshold Values from Output .cdf File**  
**NOTE:** This file contains the time and inter-arrival threshold to be used when generating the size distribuions. If threshold values need to be occasionally modified, or if processing was done in chunks and needs to be combined into one file, make sure the final netCDF contains the same variables listed below.  
**Time:** Particle time (length must equal the # of particles) [type: double; units: HHMMSS]  
**threshold:** Inter-arrival time threshold (length must equal the # of particles) [type: double; units: s]  

### Size Distribution (SD) Variables

Variables outputted from _sizeDist_ are saved with a combination of dimensions: number of size bins (varies based on configuration), number of area ratio bins (10; ranging between 0.1 and 1 by increments of 0.1), time (variable based on flight duration), and habit (10; ordered as: spherical, linear, oriented, tiny, hexagonal, irregular, graupel, dendrite, aggregate). Global attributes of the software used, institution name, time of file creation, project dataset, PbP file source path, probe type, sample area and maximum dimension methods used, and active optional parameters are outlined in the file's metadata.  

**time:** Aircraft time in UTC [dimensions: time; units: HHMMSS]  
**bin_min:** Bin minimum size [dimensions: size; units: mm]  
**bin_max:** Bin maximum size [dimensions: size; units: mm]  
**bin_mid:** Bin midpoint size [dimensions: size; units: mm]  
**bin_dD:** Bin size [dimensions: size; units: mm]  
**conc_minR:** Size distribution using the maximum dimension [dimensions: size x time; units: cm^-4]  
**area:** Size distribution partitioned by area ratio (ar=0.1:0.1:1.0) [dimensions: area ratio x size x time; units: cm^-4]  
**conc_AreaR:** Size distribution using the area-equivalent diameter [dimensions: size x time; units: cm^-4]  
**n:** Number concentration [dimensions: time; units: cm^-3]  
**total_area:** Binned projected area (extinction) [dimensions: size x time; units: mm^2/cm^-4]  
**mass:** Binned mass using habit-specific m-D relations [dimensions: size x time; units: g/cm^-4]  
**habitsd:** Size distribution partitioned by habit [dimensions: habit x size x time; units: cm^-4]  
**re:** Effective radius [dimensions: time; units: mm]  
**ar:** Mean area ratio following a minimum enclosing circle [dimensions: time]  
**massBL:** Binned mass using an m-A relation [dimensions: size x time; units: g/cm^-4]  
**Reject_ratio:** Percent of particles rejected for each time interval [dimensions: time; units: %]  
**vt:** Binned mass-weighted terminal velocity [dimensions: size x time; units: g/cm^-4]  
**Prec_rate:** Binned precipitation rate [dimensions: size x time; units: mm/hr]  
**habitmsd:** Binned mass partitioned by habit [dimensions: habit x size x time; units: g/cm^-4]  
**Calcd_area:** Binned mean particle area using habit-specific A-D relations [dimensions: size x time; units: mm^2/cm^-4]  
**count:** Binned particle count for all accepted particles [dimensions: size x time]  
**mean_aspect_ratio_rectangle:** Binned mean aspect ratio following a rectangular fit [dimensions: size x time]  
**mean_aspect_ratio_ellipse:** Binned mean aspect ratio following an elliptical fit [dimensions: size x time]  
**mean_area_ratio:** Binned mean area ratio following a minimum enclosing circle [dimensions: size x time]  
**mean_perimeter:** Binned mean perimeter [dimensions: size x time]  
Variables with "REJ" appended retain the above definitions for particles that have been rejected  
**sum_IntArr:** Sum of inter-arrival times, excluding the overload time for particles affected by saving of image data [dimensions: time; units: s]  
**sample_vol:** Binned sample volume [dimensions: size x time; units: cm^3]  

## Processing Techniques

### PbP Techniques

* Dmax following a minimum enclosing circle, rectangle, and ellipse follows the CGAL library ([https://www.cgal.org/](https://www.cgal.org/)) using C++ code compiled within MATLAB wrappers  
* [Korolev (2007)](http://journals.ametsoc.org/doi/abs/10.1175/JTECH1980.1) correction applied to hollow, spherical particles (not to be used with ice crystals)  

### IAT Threshold Techniques

* tau_1 and tau_2 are determined following [Field et al. (2006)](https://journals.ametsoc.org/doi/abs/10.1175/JTECH1922.1)  
* The bimodal fit relies on initial (beta) coefficients, with up to 1000 iterations allowed for the distribution parameters to converge on a value  
**NOTE:** If the distribution does not represent a bimodal distribution well, then the fit will be ill-constrained and the determined threshold will need to be manually adjusted.  

### SD Techniques

* Option to reject particles using a constant inter-arrival time threshold, one that is constant for provided time ranges, or one that is assigned to subsets of particles  
* Mass distribution functions M(D) are computed two ways: (1) using the m-A relationship following [Baker & Lawson (2006)](https://journals.ametsoc.org/doi/10.1175/JAM2398.1), and (2) using several habit-specific m-D relationships following [McFarquhar et al. (2002)](https://journals.ametsoc.org/doi/abs/10.1175/1520-0469%282002%29059%3C2458%3AANPOSS%3E2.0.CO%3B2) and subsequently applied in [Jackson et al. (2012)](http://onlinelibrary.wiley.com/doi/10.1029/2012JD017668/abstract)  
* Area distribution function A(D) is computed using several habit-specific A-D relationships for particles entirely in the photodiode array  
* Terminal velocity distributions are computed one of two ways: (1- default) using the modified Best Number following Heymsfield and Westbrook (2010), or (2) using [Mitchell (1996)](https://journals.ametsoc.org/doi/abs/10.1175/1520-0469%281996%29053%3C1710%3AUOMAAD%3E2.0.CO%3B2), a special case from Heymsfield and Westbrook (2010) with different parameter coefficients  
* Mean aspect ratio distributions (elliptical and rectangular fits) and mean area ratio distributions are computed from particles entirely in the photodiode array  
* Effective radius computed following [Fu (1996)](https://journals.ametsoc.org/doi/abs/10.1175/1520-0442%281996%29009%3C2058%3AAAPOTS%3E2.0.CO%3B2)  
* Particle precipitation rate computed using particle mass from habit-specific m-D relations and from the particle's terminal velocity (see methodology above)