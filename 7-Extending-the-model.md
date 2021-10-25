For the GLOBIO 4 administrator(s) it is possible to modify and extend
the framework and model. This chapter provides information how this can
be done.

# Directory and file structure

After installing GLOBIO 4 the main directory contains the following sub
directories:
```
  \                    Main GLOBIO directory.
  \Calculations        The GLOBIO calculations.
  \Common              Common Python modules.
  \Config              Configurations files.
  \Core                Core Python modules.
  \LanduseAllocation   Discrete land-use allocation modules.
  \Preprocessing       Pre-processing modules.
  \Scripts             Scripts examples.
  \Suitability         Suitability modules.
  \Test                For testing.    
    \Calculations      Test calculations.
    \Core              Core Python testing modules.
    \TestInfo          Test run info.
    \TestScripts       Test scripts.
  \Tools               Extra tools.
  \Workers             Multiprocessing modules.
```
In several directories a file \_\_init\_\_.py exists. In Eclipse/PyDev
this file indicates the directory is a Python package.

## Main directory

The GLOBIO main directory contains the command file to run GLOBIO 4. The
following file is present:

```bash
globio4.bat
```

The Windows bat-file to run GLOBIO 4.

```bash
globio4.sh
```

The Linux shell-file to run GLOBIO 4.

```bash
run.bat
```

The Windows bat-file to run a python script.

```bash
run.sh
```

The Linux shell-file to run a python script.

```bash
run_arcgis.bat
```

The Windows bat-file to run a python script with arcpy.

## Directory -- Calculations

The directory \\Calculations contains the GLOBIO_ files with the GLOBIO
4 calculations. The following files are present:

```
GLOBIO_CalcAquaticAAPFD.py

Calculates the Ammended Annual Proportional Flow Deviation..
```

GLOBIO_CalcAquaticFRHLU.py

Calculates the anthropogenic landuse fractions in upstream catchments
(FRHLU).

GLOBIO_CalcAquaticFloodplainAAPFDMSA.py

Calculates the AAPFD MSA for floodplains..

GLOBIO_CalcAquaticFloodplainMSA.py

Calculates the aquatic MSA for floodplains.

GLOBIO_CalcAquaticLakeDeepMSA.py

Calculates the aquatic MSA for deep lakes.

GLOBIO_CalcAquaticLakeReservoirCyanoBacteria.py

Calculates the concentration cyano bacteria in lakes and reservoirs.

GLOBIO_CalcAquaticLakeReservoirWaterTemperature.py

Calculates the median surface water temperature across months in lakes
and reservoirs.

GLOBIO_CalcAquaticLakeShallowMSA.py

Calculates the aquatic MSA for shallow lakes.

GLOBIO_CalcAquaticMSA.py

Calculates the total aquatic MSA.

GLOBIO_CalcAquaticReservoirMSA.py

Calculates the aquatic MSA for reservoirs.

GLOBIO_CalcAquaticRiverAAPFDMSA.py

Calculates the AAPFD MSA for rivers.

GLOBIO_CalcAquaticRiverFRHLUMSA.py

Calculates the landuse MSA for rivers.

GLOBIO_CalcAquaticRiverFragmentationMSA.py

Calculates the aquatic MSA for river fragmentation.

GLOBIO_CalcAquaticRiverMSA.py

Calculates the aquatic MSA for rivers.

GLOBIO_CalcAquaticWetlandFloodplainFRHLUMSA.py

Calculates the aquatic landuse MSA for wetlands and floodplains.

GLOBIO_CalcAquaticWetlandLossFractions.py

Calculates the fractions of loss and actual wetlands.

GLOBIO_CalcAquaticWetlandMSA.py

Calculates the aquatic MSA for wetlands.

GLOBIO_CalcClimateChangeMSA.py

Calculates the MSA impact of an increase in global mean temperature
induced by climate change.

GLOBIO_CalcDiscreteLanduseAllocation.py

Calculates the discrete land-use allocation.

GLOBIO_CalcDominantLanduse.py

Calculates dominant land-use.

GLOBIO_CalcHumanEncroachmentMSA.py

Calculates the MSA impact of human encroachment, facilitated through
access provided by land-use.

GLOBIO_CalcHumanEncroachmentMSA_V2.py

Calculates the MSA impact of human encroachment, facilitated through
access provided by land-use. This version uses settlement shapefiles as
input.

GLOBIO_CalcHumanEncroachmentMSA_V3.py

Calculates the MSA impact of human encroachment, facilitated through
access provided by land-use. In this version the formula are updated.

GLOBIO_CalcInfraDisturbanceMSA.py

Calculates the MSA impact of the disturbance of natural habitat through
the proximity of infrastructure.

GLOBIO_CalcInfraFragmentationMSA.py

Calculates the MSA impact of the fragmentation of natural habitat by
both land-use and infrastructure;

GLOBIO_CalcLanduseBiomesMSA.py

Calculates the MSA impact of eradication or modification of natural
habitat through land-use. Uses a one-to-one lookup file.

GLOBIO_CalcLanduseMSA.py

Calculates the MSA impact of eradication or modification of natural
habitat through land-use. Uses a one-to-one lookup file.

GLOBIO_CalcNaturalLanduse.py

Calculates natural land-use.

GLOBIO_CalcNDepositionMSA.py

Calculates the MSA impact of eutrophication induced by atmospheric
nitrogen deposition.

GLOBIO_CalcSettlements.py

Calculates settlements landuse.

GLOBIO_CalcSettlementDistance.py

Calculates the nearest distance to settlements.

GLOBIO_CalcTerrestrialMSA.py

Calculates the overall MSA impact.

GLOBIO_CompareRasters.py

Compares two rasters and calculates the differences. This module can be
used to compare a raster to its reference to check if changes in the
code has no effect on the results.

GLOBIO_ZonalMean.py

Calculates the zonal mean.

For detailed information about the calculations see "GLOBIO 3.5 model
description (summary), 4 December 2015".

## Directory -- Common

The directory \\Common contains Python modules with general common used
methods. The following files are present:

Timer.py

General timer class.

Utils.py

General utility methods.

## Directory -- Config

The directory \\Config contains Python modules and GLOBIO scripts with
configuration settings. The following Python modules are present:

Constants_Config.py

Defines all constants.

Types_Config.py

Defines all types.

Variables_Config.py

Defines the predefined global variables. All these variables are
required by the GLOBIO application.

The following GLOBIO configuration files are present:

Globio_Aquatic.glo

Defines the predefined Aquatic calculation modules.

Globio_Aquatic_Preprocessing.glo

Defines the predefined Aquatic preprocessing modules.

Globio_Config.glo

Defines additional predefined global variables and sets initial values.
The variables defined here are not required by the GLOBIO application.
They are used in the defined calculation modules.

Globio_ConfigLinux.glo

Optional. Defines additional predefined global variables and sets
initial values when running under Linux. If this file is not found the
default *Globio_Config.glo* file is used.

Globio_Modules.glo

Defines the predefined calculation modules.

Globio_Utilities.glo

Defines the predefined utility modules.

**LanduseAllocation.glo**

Defines the land-use allocation module.

## Directory -- Core

The directory \\Core contains the core Python modules. The following
Python modules are present:

AppUtils.py

General application utility methods.

CSVFile.py

A class for reading CSV files.

CalculationArcGIS.py

The base class for ArcGIS calculations.

CalculationBase.py

The base class for all GLOBIO\_ calculations.

CellArea.py

A module for calculating raster cell areas.

CellArea_v2.py

A module for calculating raster cell areas. This module uses the
geographiclib library.

Commands.py

A class used when parsing run configuration files.

Constants.py

A class for constants.

Convert.py

A module for converting rasters and vector datasets.

DocUtils.py

A module for showing doc information.

Error.py

A module with used error numbers and messages.

Globals.py

A module with global variables.

Globio4.py

The main GLOBIO 4 module.

Grass.py

A class for doing calculations in GRASS.

Logger.py

A class for logging.

Lookup.py

A class for reading lookup csv files and performing the value lookup.

Monitor.py

A class for getting information about the memory and disk usage during a
run.

Raster.py

A class for reading and writing to raster datasets and performing raster
calculations.

RasterUtils.py

Raster utility methods.

ScriptBase.py

Several classes used for executing blocks with commands.

ScriptLines.py

A class to contain information about a script line (content, script
file, line number etc.).

Types.py

A class for types.

Variables.py

A class for variables.

Vector.py

A class for reading and writing vector datasets.

VectorUtils.py

Vector utility methods.

WorkerBase.py

A base class for multiprocessing calculations.

## Directory -- LandAllocation

The directory \\LandAllocation contains additional Python modules used
for the Discrete Land-use Allocation calculation. The following Python
modules are present:

ClaimFile.py

A class for reading land-use claim files.

LanduseType.py

A class for storing land-use type information.

## Directory -- Preprocessing

The directory \\Preprocessing contains Python modules for creating input
data for the Aquatic module. The following configuration files are
present:

GLOBIO_AquaticConnectedRivers.py

Converts connected riversegments to rivers (multi-lines).

GLOBIO_AquaticConvert.py

Performs several conversion actions.

GLOBIO_AquaticDrainageToRivers.py

Extracts riversegments based on a discharge threshold.

GLOBIO_AquaticDrainageToRivers_V2.py

Extracts riversegments based on a discharge threshold.

GLOBIO_AquaticFractions.py

Merges watertype fractions from different sources to one set of
watertype fractions.

GLOBIO_AquaticFragmentationDamDensity.py

Calculates the damdensity as an indicator for river fragmentation.

GLOBIO_AquaticFragmentationFragmentLength.py

Calculates the river fragment length as an indicator for river
fragmentation.

GLOBIO_AquaticFragmentationRCI.py

Calculates the River Connectivity Index (RCI) as an indicator for river
fragmentation.

GLOBIO_AquaticLakeReservoirFractions.py

Calculates fractions for lakes and reservoirs.

GLOBIO_AquaticRiverFractions.py

Calculates fractions for rivers.

GLOBIO_AquaticRiverFractions_V2.py

Calculates fractions for rivers.

GLOBIO_AquaticRiverFragments.py

Creates river fragments (i.e. parts separated by dams) from river
segments.

GLOBIO_AquaticSplitRivers.py

Splits river segments at (nearby) dams.

GLOBIO_AquaticStreamflow30sec

Creates a 30sec raster with downscaled (pcr-globwb) streamflow
discharge.

## Directory -- Scripts

The directory \\Scripts contains some example GLOBIO run scripts. The
following configuration files are present:

Run_LanduseAllocation_eu.glo

Calculates the discrete land-use allocation for Europe.

Run_LanduseAllocation_wrld.glo

Calculates the global discrete land-use allocation.

Run_All.glo

Executes a full run of the terrestric part of GLOBIO.

Run_Aquatic_All.glo

Executes a full run of the aquatic part of GLOBIO.

Run_Aquatic_Preprocessing_All.glo

Executes a full run of the aquatic preprocessing part of GLOBIO.

Settlements.glo

Calculates the settlements land-use.

## Directory -- Suitability

The directory \\Suitability contains additional Python modules used for
calculate land-use suitability rasters.

Several scripts which use ESRI ArcPy so an ArcGIS license is required.

## Directory -- Workers

The directory \\Workers contains Python modules which are mainly used by
the pre-processing modules and implement WorkerBase derivatives for
doing multiprocessing calculations. The following configuration files
are present:

AquaticConnectedRivers.py

Converts connected riversegments to rivers (multi-lines).

AquaticDrainageToRivers.py

Extracts riversegments based on a discharge threshold.

AquaticFragmentationFragmentLength.py

Calculates the river fragment length as an indicator for river
fragmentation.

AquaticFragmentationRCI.py

Calculates the River Connectivity Index (RCI) as an indicator for river
fragmentation.

AquaticLakeReservoirFractions.py

Calculates fractions for lakes and reservoirs.

AquaticRiverFractions.py

Calculates fractions for rivers.

AquaticRiverFragments.py

Creates river fragments (i.e. parts separated by dams) from river
segments.

RasterFunc.py

Miscellaneous multiprocessing raster functions.

## Directory -- Test

The directory \\Test contains several files used during testing.

## Directory -- Tools

The directory \\Tools contains additional tools.

# Naming guidelines

When modifying the Python code or creating new Python modules the
following naming guidelines can be used:

-   Use *\<name>RasterName* for the full path and name of a raster.
-   Use *\<name>Raster* for the Raster class instance.
-   Use *\<name>Ras* for the raster numpy array.

# Adding new GLOBIO calculations

In GLOBIO 4.0 every calculation is programmed as a class. The class
should be derived from the base class "CalculationBase". The main method
which is executed when calculation is run, is the method "run". This
should be the starting point of your own calculation. It is allowed to
extend your class with new methods.

To prevent errors when you edit the source code it is preferred to used
an editor with Python syntax highlighting, for example PythonWin or
PyScripter. In most cases type errors are shown as soon as you type.
When using Eclipse with PyDev the Python code is checked for additional
errors.

For extending GLOBIO 4.0 and adding new calculations do the following
steps.

## Step 1 -- Create new GLOBIO\_ file

Create a new file in the directory \\Calculations. The file name
**must** start with "GLOBIO\_" in capital characters.

It is important to use the proper name because the calculation module is
located, loaded and executed by using this name.

To save much typing copy an existing calculation file and rename.

## Step 2 -- Edit the contents of the file

Open the file in an editor and add or modify the following items.

Change the name of the class and add a description. The name of the
class should be **exactly** the same as the name of the file (but
without the extension .py).

For example:

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

class **GLOBIO_CalcLanduseBiomesMSA**(CalculationBase):

*\"\"\"*

Calculates a raster with the MSA of landuse and biomes.

\"\"\"

Add or modify the run method.

For example:

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

def **run**(*self*,\*args):

*\"\"\"*

IN EXTENT Extent

IN RASTER Landuse

IN RASTER Biomes

IN FILE LookupCsv

OUT RASTER LanduseMSA

\"\"\"

The structure of the docstring (starting and ending with \"\"\") is
important and should contain the definitions of the arguments. They are
defined in the same way as the arguments of scenarios and modules and
are also used to do type checking and checking input and output.

Add or modify the checking and getting of the run arguments.

For example:

\@ Check number of arguments.

if len(args)\<=4:

Err.raiseGlobioError(Err.InvalidNumberOfArguments2,len(args),*self*.name)

\@ Get arguments.

extent = args\[0\]

luRasterName = args\[1\]

bioRasterName = args\[2\]

lookupFileName = args\[3\]

outRasterName = args\[4\]

Check if the arguments are valid. For output variables add an extra
option: True.

For example:

\@ Check arguments.

*self*.checkExtent(extent)

*self*.checkRaster(luRasterName)

*self*.checkRaster(bioRasterName)

*self*.checkLookup(lookupFileName)

*self*.checkRaster(outRasterName,True)

Do some general tasks like getting the minimum cell size, aligning the
extent and setting some class members.

For example:

\@ Get the minimum cellsize for the output rasters.

inRasterNames = \[luRasterName,bioRasterName\]

cellSize = *self*.getMinimalCellSize(inRasterNames)

Log.info(*\"Using cellsize: %s\"* % cellSize)

\@ Align extent.

extent = RU.alignExtent(extent,cellSize)

\@ Set members.

*self*.extent = extent

*self*.cellSize = cellSize

*self*.outDir = os.path.dirname(outRasterName)

Read the input rasters and check their extent and cell size. If
necessary resize the extent and resample to the proper cell size.

For example:

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Read the landuse raster and prepare.

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Reads the landuse raster and resizes to extent and resamples to
cellsize.

luRaster =
*self*.readAndPrepareInRaster(extent,cellSize,luRasterName,*\"landuse\"*)

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Read the biomes raster and prepare.

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Reads the biomes raster and resizes to extent and resamples to
cellsize.

bioRaster =
*self*.readAndPrepareInRaster(extent,cellSize,bioRasterName,*\"biomes\"*)

Do your calculations.

For example:

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Lookup the MSA value for landuse and biomes.

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

\@ Do lookup.

lookupFieldTypes = \[*\"I\"*,*\"I\"*,*\"F\"*\]

lookupMainFieldName = *\"LANDUSE\"*

outRaster = *self*.reclassUniqueValuesTwoKeys(luRaster,bioRaster,

lookupFileName,lookupFieldTypes,

lookupMainFieldName,np.float32)

Save the output raster and cleanup.

For example:

\@ Close and free the input rasters.

luRaster.close()

luRaster = None

bioRaster.close()

bioRaster = None

\@ Save the output raster.

Log.info(*\"Writing %s\...\"* % outRasterName)

outRaster.write(outRasterName)

\@ Close and free the output raster.

outRaster.close()

outRaster = None

Add some test code.

For example:

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

if \_\_name\_\_ == *\"\_\_main\_\_\"*:

try:

indir = *r\"Q:\\Data\\Globio4\\G_data\\pbl\\tif\"*

lookupdir = *r\"P:\\Project\\Globio4\\data\\Lookup\"*

outdir = *r\"C:\\Temp\\Globio4\\out\"*

pCalc = GLOBIO_CalcLanduseBiomesMSA()

ext = GLOB.constants\[*\"world\"*\].value

lu = os.path.join(indir,*\"glc2000.tif\"*)

bio = os.path.join(indir,*\"gmnlct_2010.tif\"*)

lut = os.path.join(lookupdir,*\"LanduseBiomesMSA.csv\"*)

out = os.path.join(outdir,*\"LanduseBiomesMSA.tif\"*)

if RU.rasterExists(out):

RU.rasterDelete(out)

pCalc.run(ext,lu,bio,lut,out)

except:

Log.err()

And test the calculation by executing the Python file in for example
PythonWin. PyScripter or Eclipse.

## Step 3 -- Call the GLOBIO calculation in a run configuration file

For example create a module which calls the GLOBIO calculation.

@\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--

BEGIN_MODULE CalcLanduseBiomesMSA(IN EXTENT Extent,

IN RASTER Landuse,

IN RASTER Biomes,

IN FILE LanduseBiomesMSALookup,

OUT RASTER LanduseMSA)

GLOBIO_CalcLanduseBiomesMSA(\$Extent,\$Landuse,\$Biomes,

\$LanduseBiomesMSALookup,\$LanduseMsa)

END_MODULE

It is not necessary to do any additional configuration to use your new
calculation.