All questions can be posted on GitHub as an issue or emailed to matt@matthewniznik.com

ClickHist is funded by NASA grant NNX14AR75G, PI: Brian Mapes, University of Miami<br>
We gratefully acknowledge this financial support.

**Last Edited:** 2/3/2016<br>
(Current as of Version 0.28)

Before you get started, quickly check the system requirements to make sure you are running a supported Operating System. Then you can jump to the "Dive Right In" section for a fast start using the recommended installation method.

# System Requirements

**For ClickHist:**

Operating System: Mac OS X or Linux<br>
Python 2.7/3.5 (other versions may work, but untested)<br>
(specific Python packages needed: [matplotlib](http://matplotlib.org/), [scipy](scipy.org), [numpy](numpy.org))<br>
[IPython](http://ipython.org/) with IPython Notebook using the same version of Python as above<br>

**For CHAD:**

(specific Python packages needed for CHAD: [netcdf4](https://github.com/Unidata/netcdf4-python))<br>
Unidata's Integrated Data Viewer ([IDV](http://www.unidata.ucar.edu/downloads/idv/nightly/index.jsp), latest nightly build if you want .zidv functionality to work)

# Drive Right In

Here we will use an easy recommended setup to get you started on ClicHist quickly! (If you are installing Python and the required packages in a different way, you'll only need to follow steps 2.5 (only if you are using CHAD), 5, and 6.)

(1) Download [anaconda](https://store.continuum.io/cshop/anaconda/).<br>
(2) Download the notebooks, all ClickHist and ClickHistDo modules, and the IDV load bundles from ClickHist on Github to your favorite directory (let's call it .../ClickHist/ for now).<br>
(2.5) (Download [IDV](http://www.unidata.ucar.edu/downloads/idv/nightly/index.jsp), latest nightly build if you're using CHAD.)<br>
(3) Create a clickhist environment with one the following commands. (You can change the name after the `-n` flag to something else):

Bare Minimum ClickHist (No IDV/netCDF4):

**Python 2.7:** `conda create -n clickhist python=2.7 scipy matplotlib ipython notebook qtconsole`<br>
**Python 3.5:** `conda create -n clickhist python=3.5 scipy matplotlib ipython notebook qtconsole`<br>

CHAD:

**Python 2.7:** `conda create -n clickhist python=2.7 scipy matplotlib ipython notebook qtconsole basemap netcdf4`<br>
**Python 3.5:** `conda create -n clickhist python=3.5 scipy matplotlib ipython notebook qtconsole basemap netcdf4`<br>

This command is recommended if you have issues with matplotlib or netCDF4 crashing:

**Python 2.7** `conda create -n clickhist python=2.7 scipy matplotlib=1.4.3 ipython notebook qtconsole basemap netcdf4=1.1.8`<br>

(4) Activate the environment with (if you changed the name in (3), change it here too):

`source activate clickhist`<br>

(5) Run 'ipython notebook' within your .../ClickHist/ folder.<br>

(6) From there, you can test ClickHist by simply opening the ClickHistLoader_RandomData IPython notebook and running it!<br>

# Creating a ClickHist Instance

ClickHist(xBinEdges,yBinEdges,xData,yData,**kwargs)

<b>xBinEdges</b>, <b>yBinEdges</b>: numpy arrays containing all edges of bins (Example: np.array([0,2,4,6,8,10]) for bin 1 ranging 0-2, bin 2 ranging 2-4, etc.)

<b>xData</b>,<b>yData</b>: the x and y data locations of each scatter point. ClickHist will flatten an n-dimensional array to 1 dimension.

### **kwargs (optional keyword arguments):

<b>maxPlottedInBin</b>: the maximum number of points plotted in any given bin. The histogram calculation will still use all points, but this is useful to avoid drawing so many points that it is impossible to distinguish between them in densely populated bins. Default is 1000.

<b>figX</b> and <b>figY</b>: the number of pixels the ClickHist should take up in the indicated dimension. Default is figX=800, figY=800.

<b>figDPI</b>: the pixel density of the ClickHist. Default is 150.

<b>xVarName</b> and <b>yVarName</b>: Variable names to be used in the axis labels and title. Defaults are xVarName='xVar' and yVarName='yVar'.

<b>xUnits</b> and <b>yUnits</b>: Unit names used in the axis labels. Default is 'units'. (Note: Future versions will likely omit the units if not provided by the user.)

<b>xFmtStr</b> and <b>yFmtStr</b>: Format strings to indicate how the axis labels should appear. Default is "{:.1f}", or 1 number after the decimal point. (For more information on Python format strings, see here.)

<b>metadata</b>: Information about the source of the data that will be displayed in a pop-up box when the .xidv bundle is loaded and as overlay text for any movies or images generated with the .isl script.

## For the CHAD implementation:

In addition to the above, CHAD also needs a functioning ClickHistDo (in the file ClickHistDo_IDV.py):

ClickHistDo(lons,lats,times,startDatetime,bundleInFilename,**kwargs)

<b>lons</b>: an array containing the longitudes of the x and y data passed to ClickHist
<b>lats</b>: an array containing the latitudes of the x and y data passed to ClickHist
<b>times</b>: an array containing the times of the x and y data passed to ClickHist (as indicated in the notebooks, this should be converted from its default units to seconds for compatibility)
<b>startDatetime</b>: a python datetime object that is the reference point from which the
values in <i>times</i> differ (e.g. if <i>startDatetime</i> is January 1, 2005 at 0:00, then datetime.datetime(2005,1,1,0,0,0), and the values in <i>times</i> should be 'seconds since Jan 1, 2005 0:00)
<b>bundleInFilename</b>: the filename with .xidv extension (but without path - this is taken care of in the code) of the template bundle that will be processed into any ClickHist output
<b>sessionLogFilename</b>: the filename (without .ipynb extension) that the user's progress will be saved to

### **kwargs (optional keyword arguments):

<b>xVarName</b> and <b>yVarName</b>: Variable names to be used in the output IDV bundle files. Defaults are 'xVar' and 'yVar'.

<b>lonOffset</b> and <b>latOffset</b>: The distance, in degrees, from the center of the display window in IDV to any edge in the horizontal (longitude) or vertical (latitude) (e.g. lonOffset = 5.0 means the distance from screen bottom to top is 10 degrees)

<b>dtFromCenter</b>: The amount of time that precedes and follows the central time in the time controls (e.g. 2 hours means that the loop will start 2 hours before the event and end 2 hours afterwards)

These two pieces are assembled in the final cell of the CHAD notebook. ClickHist.setDo() takes a ClickHistDo module and stores it so that when the time comes, those instructions can be executed.

# Output

## For the CHAD implementation:

After a successful second click, CHAD should output an .xidv bundle in the .../ClickHist/Output/GeneratedBundles/ folder as well as an .isl file in the .../ClickHist/Output/ImageScripts/ folder. The format for the filename is as follows:

xVar_yVar_percentileXVar_percentileYVar_degE_degN_YYYYMMDD_HHMM.xidv

<b>xVar</b>, <b>yVar</b>: The x and y variable names used in the CHAD that generated this file

<b>percentileXVar</b>, <b>percentileYVar</b>: The percentiles into which the particular x and y data fall, calculated using all data that was loaded upon that CHAD's creation multiplied by 10000 and truncated (e.g. 95.243 percentile would appear as 95243 in the filename)

<b>degE</b>, <b>degN</b>: The central location of the event (degrees West should be 360-degE while degrees South are negative)

<b>YYYYMMDD_HHMM</b>: The year, month, day, hour, and minute of the event upon which the bundle's time axis is centered

Running the .isl script in the .../ClickHist/Output/ImageScripts/ folder will generate a movie, still image, and .zidv bundle whose names match the .xidv bundle. While the movie and image appear in the .../ClickHist/Output/Images/ folder, the .zidv bundle appears in the .../ClickHist/Output/GeneratedBundlesZ/ folder.

(For help with Unidata's IDV and how to use .xidv and .zidv bundles as well as .isl scripts, see the [official IDV documentation](http://www.unidata.ucar.edu/software/idv/docs/userguide/toc.html#index.html).)

# Editing the ClickHistLoader

In general, an effort has been made to make the user-editable parts of the notebooks in the first cell and not elsewhere. If you can find an instance of something that is likely to be changed in another implementation and should be moved to the first cell, please let me know.

# Creating a Custom ClickHistDo

(Coming soon! For an example of one, look at ClickHist_IDV.py and ClickHistDo_IDV.py.)