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

The data are populated using a csv file of the following form:

For source data, create a data_src dict with the following attributes:
* csv_path: path to csv file*
* starttime: startime for PSD
* endtime: endtime for PSD 
* color: matplotlib marker color
* symbol: matplotlib marker symbol
* size: matplotlib marker size
* label: matplot lib legend label
* unit: matplotlib unit label for colorbar
* klass: class of object (scnl, city, event)

All matplotlib objects can be overridden after the magD obj by setting the magD.markers 
<pre>
# example
data_srcs = {'existing_bb':
             {
                 'csv_path': 'csv/2019_eew/existing_bb.csv',
                 'starttime': '2019-01-01',
                 'endtime': '2019-03-31',
                 'color': 'Yellow',
                 'symbol': '^',
                 'size': 50,
                 'label': "Existing BB",
                 'unit': 'Mw',
                 'klass': 'scnl'
             },
             'existing_sm':
             {
                 'csv_path': 'csv/2019_eew/existing_sm.csv',
                 'starttime': '2019-01-01',
                 'endtime': '2019-03-31',
                 'color': 'blue',
                 'symbol': 'o',
                 'size': 50,
                 'unit': 'Mw',
                 'label': "Existing SM",
                 'klass': 'scnl'
             },
             'current':
             {
                 'csv_path': 'csv/2019_eew/current.csv',
                 'starttime': '2019-01-01',
                 'endtime': '2019-03-31',
                 'color': 'yellow',
                 'symbol': '^',
                 'size': 50,
                 'unit': 'Mw',
                 'label': "Existing",
                 'klass': 'scnl'
             }
             }
</pre>
MagD performs a grid analysis of the input boundaries and at each origin analysis each station for lowest detectable magnitude using PSD plots. 
![Alt text](https://github.com/pnsn/magD/blob/master/readme_images/mag_thresh_4th.png "Four station PSD solution")

Note the 4th such station may not necessarily be the 4th closest stations (i.e., red triangle). 

![Alt text](https://github.com/pnsn/magD/blob/master/readme_images/core.png "PSD with distance curves")

If an event can be detected (plotted above the modal curve) only if it is greater than modal noise



