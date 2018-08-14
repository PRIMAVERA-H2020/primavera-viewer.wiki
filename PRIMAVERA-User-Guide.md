# Using the package

### Information

The operation of this package requires arguments such as variables, timespan constraints, models to be compared, etc to be specified on the command line. The data sources themselves must be linked to the the pathways defined in the package using a .json configuration file. 

### Producing a JSON configuration file

The JSON file relates the relevant source data directory structure to that used in the primavera-viewer package. 

The conventional method for structuring PRIMAVERA data uses the CMIP6 Data Reference Syntax described in detail at https://docs.google.com/document/d/1h0r8RZr_f3-8egBMMh7aqLwy3snpD6_MrDz1q8n5XUk/.

An example illustrating how to construct a .json configuration file is included in `primavera_viewer/EXAMPLES` directory of the package.

### Command line operations

```
usage: PRIMAVERA_comparison.py [-h] [-var VARIABLE [VARIABLE ...]]
                               [-mod MODELS [MODELS ...]]
                               [-ens ENSEMBLES [ENSEMBLES ...]]
                               [-stat STATISTICS] [-out OUTPUT_TYPE]
                               [-styr START_YEAR] [-enyr END_YEAR]
                               [-lat LATITUDE_POINT] [-lon LONGITUDE_POINT]
                               [-latmin LATITUDE_MIN_BOUND]
                               [-latmax LATITUDE_MAX_BOUND]
                               [-lonmin LONGITUDE_MIN_BOUND]
                               [-lonmax LONGITUDE_MAX_BOUND]

optional arguments:
  -h, --help            show this help message and exit
  -var VARIABLE [VARIABLE ...], --variable VARIABLE [VARIABLE ...]
                        input variable
  -mod MODELS [MODELS ...], --models MODELS [MODELS ...]
                        input models to compare
  -ens ENSEMBLES [ENSEMBLES ...], --ensembles ENSEMBLES [ENSEMBLES ...]
                        input ensemble members to compare
  -stat STATISTICS, --statistics STATISTICS
                        input statistics for data analysis
  -out OUTPUT_TYPE, --output_type OUTPUT_TYPE
                        type of output required from comparison tool
  -styr START_YEAR, --start_year START_YEAR
                        input start year constraint
  -enyr END_YEAR, --end_year END_YEAR
                        input end year constraint
  -lat LATITUDE_POINT, --latitude_point LATITUDE_POINT
                        input latitude point constraint
  -lon LONGITUDE_POINT, --longitude_point LONGITUDE_POINT
                        input longitude point constraint
  -latmin LATITUDE_MIN_BOUND, --latitude_min_bound LATITUDE_MIN_BOUND
                        input latitude min bound constraint
  -latmax LATITUDE_MAX_BOUND, --latitude_max_bound LATITUDE_MAX_BOUND
                        input latitude max bound constraint
  -lonmin LONGITUDE_MIN_BOUND, --longitude_min_bound LONGITUDE_MIN_BOUND
                        input longitude min bound constraint
  -lonmax LONGITUDE_MAX_BOUND, --longitude_max_bound LONGITUDE_MAX_BOUND
                        input longitude max bound constraint
```
