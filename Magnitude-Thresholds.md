## Params
* lat_min, float
* lat_max = float
* lon_min = float
* lon_max = float
* resolution = float (grid resolution to analyze)
* num_solutions = int (number of stations to use in solution)
* nyquist_correction = float
* mu = float, default 3e11
* qconst = float, default 300.0
* beta = float, default 3.5

MagD performs a grid analysis of the input boundaries and at each origin analysis each station for lowest detectable magnitude using PSD plots. 
![Alt text](https://github.com/pnsn/magD/blob/master/readme_images/mag_thresh_4th.png "Four station PSD solution")

Note the 4th such station may not necessarily be the 4th closest stations (i.e., red triangle). 

![Alt text](https://github.com/pnsn/magD/blob/master/readme_images/core.png "PSD with distance curves")

If an event can be detected (plotted above the modal curve) only if it is greater than modal noise



