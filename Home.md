### System Requirements

OS X or Linux<br>
Python 2.7 (with [matplotlib](http://matplotlib.org/) and [numpy](http://www.numpy.org/) packages, Python 3.x support in planning)<br>
[IPython Notebook](http://ipython.org/)<br>

Note: Python 2.7 and IPython Notebook are included with [anaconda](https://store.continuum.io/cshop/anaconda/), which is probably the fastest way to get requirements up to speed.

### Setup

After downloading the notebooks, all ClickHist and ClickHistDo modules, and the IDV load bundles from ClickHist on Github to your favorite directory (let's call it .../ClickHist/ for now), run 'ipython notebook' within your .../ClickHist/ folder. From there, you can test ClickHist by simply opening the ClickHistLoader_RandomData IPython notebook and run it!

### Creating a ClickHist Instance

ClickHist(xBinEdges,yBinEdges,xData,yData,**kwargs)

<b>xBinEdges</b>, <b>yBinEdges</b>: numpy arrays containing all edges of bins (Example: np.array([0,2,4,6,8,10]) for bin 1 ranging 0-2, bin 2 ranging 2-4, etc.)<br>
<b>xData</b>,<b>yData</b>: the x and y data locations of each scatter point. ClickHist will flatten an n-dimensional array to 1 dimension.

**kwargs (optional keyword arguments):

maxPlottedInBin: the maximum number of points plotted in any given bin. The histogram calculation will still use all points, but this is useful to avoid drawing so many points that it is impossible to distinguish between them in densely populated bins. Default is 1000.

figX and figY: the number of pixels the ClickHist should take up in the indicated dimension. Default is figX=800, figY=800.

figDPI: the pixel density of the ClickHist. Default is 150.

xVarName and yVarName: Variable names to be used in the axis labels and title. Defaults are xVarName='xVar' and yVarName='yVar'.

xUnits and yUnits: Unit names used in the axis labels. Default is 'units'. (Note: Future versions will likely omit the units if not provided by the user.)

xFmtStr and yFmtStr: Format strings to indicate how the axis labels should appear. Default is "{:.1f}", or 1 number after the decimal point. (For more information on Python format strings, see here.)

### Editing the ClickHistLoader


