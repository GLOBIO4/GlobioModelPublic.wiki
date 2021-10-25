Welcome to the GlobioModelPublic wiki!

# []{#anchor-1}Background

The GLOBIO model of PBL is designed to assess past, present and future
human-induced changes in biodiversity at regional to global scales. From
2015 through 2017, the GLOBIO model will be updated to better serve
upcoming biodiversity assessments and policy questions. The updated
version of the model (GLOBIO 4.0) will include additional environmental
drivers of biodiversity as well as additional biodiversity indicators,
including indicators of habitat extent, species diversity and ecosystem
services. Thus, the model will be better suited to capture the
multi-dimensionality of biodiversity.

Moreover, the model needs to be revised in order to be more flexible
with respect to its input data. The current GLOBIO model is strongly
linked to specific input data. For example, land-use and land-cover
(LULC) input to GLOBIO was derived from the GLC2000 land-cover map, with
some of the GLC2000 classes even hard-coded within the source code of
the model. Substituting such source maps with other maps and associated
classification schemes was therefore rather complicated and time
consuming.

Finally, the previous GLOBIO model is not well-suited to deal with a
series of input data, such as time series data or input data resulting
from different scenario settings. Large parts of the pre-processing and
post-processing of the input and output data needed to be done
file-by-file, which was time consuming and cumbersome.

## []{#anchor-2}Objectives

The following specific objectives are defined for the programming of
GLOBIO 4.0:

1.  enable the model to include additional drivers of biodiversity;
2.  enable the model to include additional biodiversity indicators
    (including data-intensive indicators like those to be derived from
    the distributions of a large number of species);
3.  enable the model to run based on user-defined input data (in
    particular LULC maps);
4.  enable the model to automatically generate a series of output data
    (maps) from a series of input data (e.g. time series data).

To achieve these objectives the model is redesigned and reprogrammed to
be more flexible and easy to extend.