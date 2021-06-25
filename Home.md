All questions can be posted on GitHub as an issue or emailed to matthew.niznik@colostate.edu

ClickHist is funded by NASA grant NNX14AR75G, PI: Brian Mapes, University of Miami<br>
We gratefully acknowledge this financial support.

**Last Edited:** 2/11/2016<br>
(Current as of Version 1.0.0)

Before you get started, quickly check the system requirements to make sure you are running a supported Operating System. Then you can jump to the "Dive Right In" section for a fast start using the recommended installation method.

# System Requirements

Operating System: Mac OS X or Linux<br>
Python 2.7/3.5 (other versions may work, but untested)<br>
(specific Python packages needed: [matplotlib](http://matplotlib.org/), [scipy](scipy.org), [numpy](numpy.org))<br>
[IPython](http://ipython.org/) with IPython Notebook using the same version of Python as above<br>

# Drive Right In

Here we will use an easy recommended setup to get you started on ClicHist quickly! (If you are installing Python and the required packages in a different way, you'll only need to follow steps 2, 5, and 6.)

(1) Download [anaconda](https://store.continuum.io/cshop/anaconda/).<br>

(2) Download the notebooks and all ClickHist and ClickHistDo modules from ClickHist on Github to your favorite directory (let's call it .../ClickHist/ for now).<br>

(3) Create a clickhist environment with one the following commands. (You can change the name after the `-n` flag to something else):

**Python 2.7:** `conda create -n clickhist python=2.7 scipy matplotlib ipython notebook qtconsole`<br>
**Python 3.5:** `conda create -n clickhist python=3.5 scipy matplotlib ipython notebook qtconsole`<br>

*This command is recommended instead if you have issues with matplotlib crashing:*

**Python 2.7** `conda create -n clickhist python=2.7 scipy matplotlib=1.4.3 ipython notebook qtconsole`<br>

(4) Activate the environment with (if you changed the name in (3), change it here too):

`source activate clickhist`<br>

(5) Run 'ipython notebook' within your .../ClickHist/ folder.<br>

(6) From there, you can test ClickHist by simply opening the ClickHistLoader_RandomData IPython notebook and running it!<br>

# Creating a ClickHist Instance

ClickHist(xBinEdges,yBinEdges,xData,yData,**kwargs)

<b>xBinEdges</b>, <b>yBinEdges</b>: numpy arrays containing all edges of bins (Example: np.array([0,2,4,6,8,10]) for bin 1 ranging 0-2, bin 2 ranging 2-4, etc.)

<b>xData</b>, <b>yData</b>: the x and y data locations of each scatter point. ClickHist will flatten an n-dimensional array to 1 dimension.

### **kwargs (optional keyword arguments):

<b>maxPlottedInBin</b>: the maximum number of points plotted in any given bin. The histogram calculation will still use all points, but this is useful to avoid drawing so many points that it is impossible to distinguish between them in densely populated bins. Default is 1000.

<b>figX</b>, <b>figY</b>: the number of pixels the ClickHist should take up in the indicated dimension. Default is figX=800, figY=800.

<b>figDPI</b>: the pixel density of the ClickHist. Default is 150.

<b>xVarName</b>, <b>yVarName</b>: Variable names to be used in the axis labels and title. Defaults are xVarName='xVar' and yVarName='yVar'.

<b>xUnits</b>, <b>yUnits</b>: Unit names used in the axis labels. Default is 'units'. (Note: Future versions will likely omit the units if not provided by the user.)

<b>xFmtStr</b>, <b>yFmtStr</b>: Format strings to indicate how the axis labels should appear. Default is "{:.1f}", or 1 number after the decimal point. (For more information on Python format strings, see here.)

<b>metadata</b>: A descriptive string that can be passed to whatever output the ClickHistDo is directed to make.

<b>quantiles</b>: A list of positions along the data in x and y (i.e. 95th percentile == 0.95) to draw light dotted lines. This is a visual aid for finding, say, the top 1% of cases along either axis.

# Output

Each time a second click is made, ClickHist stores a snapshot of itself in the directory ClickHist/Output/Tmp/. Using a ClickHistDo, you can add additional functionality.

# Editing the ClickHistLoader

In general, an effort has been made to make the user-editable parts of the notebooks in the top cells and not elsewhere. If you can find an instance of something that is likely to be changed in another implementation and should be moved to the first cell, please let me know.

# Creating a Custom ClickHistDo

(Coming soon! For an example of one, look at [CHAD_G5NR](https://github.com/matthewninik/CHAD_G5NR/).)