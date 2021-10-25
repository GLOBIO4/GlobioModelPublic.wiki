# The concept

Conceptually GLOBIO 4 consists of two parts: a framework and the model.
The framework deals with defining runs and running the model. The model
self performs the calculations to compute the changes in biodiversity.

From version 4.0.5 separate (pre-processing) modules like the Discrete
Land-use Allocation module, are added.

From version 4.0.12 additional (pre-processing) modules are added for
calculating Aquatic MSA indicators.

# Python, GRASS and TauDEM

Framework and model are programmed in Python. For performing specific
geographical calculations several Python libraries are used, see
Appendix 2 for the versions and installation guide. These libraries
include:

-   Numpy library for very fast raster calculations
-   Pandas library for data analysis
-   SciPy library with additional scientific (raster) algorithms
-   Shapely library for dealing with vector data
-   GDAL/OGR library for accessing vector and raster data, and
    geospatial algorithms
-   geographiclib library for calculating geodetic distances and areas
-   NetCDF library for reading and writing NetCDF files
-   TauDEM library for extracting and analyzing hydrologic info from
    topography

Additional GRASS GIS is used for raster algorithms which are not
available in the Python libraries.

All software used to realize GLOBIO 4 is free available and open source
software.

# The framework

For running the model the model needs to know which model parameters
have to be used to perform the calculation. These parameters include
input and output data sets, resolution, regional extent, buffer
distances etc. All these parameters are not hard coded in the source
code but can be specified in configuration files.

A configuration file has a specified syntax which is designed:

-   to be flexible;
-   to make it easy to extend;
-   to make it possible to run with different resolutions;
-   to make it possible to run on global or regional scale;
-   to perform multiple runs with different parameters (scenarios);
-   to perform validity checks on the parameters;
-   to make the results reproducible;
-   to be easy to read;
-   to be used without Python knowledge.

When a configuration file is run several checks are done to see if all
input data is available and the parameters are valid. These checks are
done before the actual calculation starts.

Every run is logged. A logfile with information about all model
parameters is saved in the output directory.

# The model

## Terrestrial module

In GLOBIO 4.0 the terrestrial module is implemented. Future plans
include extending GLOBIO with aquatic and environmental modules.

The terrestrial module consists of 6 impact modules each quantified in
terms of the mean species abundance (MSA). The impact modules are:

-   impact of eradication or modification of natural habitat through
    land-use;
-   impact of an increase in global mean temperature induced by climate
    change;
-   impact of eutrophication induced by atmospheric nitrogen deposition;
-   impact of the disturbance of natural habitat through the proximity
    of infrastructure;
-   impact of the fragmentation of natural habitat by both land-use and
    infrastructure;
-   impact of human encroachment, facilitated through access provided by
    land-use.

A combined impact effect on biodiversity is computed by multiplying the
MSA values of the individual impacts. In this calculation it is assumed
that the direct land-use impacts of agriculture and urban areas take
precedence over all other impacts.

## Scale and resolution

In GLOBIO 4.0 the impact is calculated raster based and on global scale,
although calculating on regional scale is possible too.

In GLOBIO 4.0 calculations are done separately for each impact module.
The resolution (i.e. cellsize) which is used for a module calculation is
determined by taking the smallest cellsize of the input rasters. For the
final result all other rasters are resampled to this resolution.

When combining individual impacts to an overall impact a user specified
resolution is used. During this calculation all rasters are resampled to
this resolution.

## Pre-processing calculations

From version 4.0.5 pre-processing modules are included and can be run
from the framework. Conceptually they are not part of the model.

# Known issues

## Bug in the Numpy library

When a run has finished executing an error message may appear due to a
bug in the Python Numpy library:

![](Pictures/10000000000001FB000000F57ABC70F18E218F14.png){width="10.901cm"
height="5.269cm"}

Probably there is a memory problem (null pointer). The raster analysis
was done correctly and this bug has no effect on the GLOBIO results.

On internet many more users had the same problem. Hopefully the bug is
resolved in the next release of OSGeo4W.

To prevent this error message dialog to be shown a Windows registry
setting can be modified. To do this run the file
*WindowsErrorReportingOff.bat* located in the GLOBIO *Tools* directory.

Caution! Use this setting only *temporary* because it affects ALL
Windows error messages dialogs!

To reset the Windows registry setting run the file
*WindowsErrorReportingOn.bat* located in the same directory.