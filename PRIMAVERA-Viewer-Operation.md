# Using the package

### Information

The operation of this package requires optional arguments to be specified on the command line:

* A data variable
* Models for comparison
* Ensemble members for comparison
* Statistical analysis required
* Output type
* Time constraints
* Location constraints

The scope of options for these arguments is dependent on the data accessible to the comparison tool. Data sources are linked to the specified input arguments (model and ensemble member) using a .json configuration file. Details of how to produce such a file and descriptions of the formatting when specifying inputs are shown below.

### Producing a JSON configuration file

The JSON file relates the relevant source data directory structure to that used in the primavera-viewer package. 

The conventional method for structuring PRIMAVERA data uses the CMIP6 Data Reference Syntax (DRS) described in detail at https://docs.google.com/document/d/1h0r8RZr_f3-8egBMMh7aqLwy3snpD6_MrDz1q8n5XUk/.

An example illustrating how to construct a .json configuration file is included in `primavera_viewer/EXAMPLES` directory of the package.

### Command line operations

Operation from the command line is performed using the command 

`$ python 3 bin/PRIMAVERA_comparison.py`

with the addition of the specified variables below required for comparison.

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
### Example comparison

A example of the command line operation comparing the annual mean timeseries of the tasmax variable for the HadGem3-GC31-HM (high-res) model and the HadGem3-GC31-HM (low-res) model, r1i1p1f1 ensemble members, for an area averaged over Greenland spanning 1950-2010 (output as a `.nc` file): 
```
$ python3 bin/PRIMAVERA_comparison.py -var tasmax -mod MOHC.HadGEM3-GC31-HM MOHC.HadGEM3-GC31-LM -ens r1i1p1f1 -stat 'annual_mean_timeseries' -out 'netCDF' -styr 1950 -enyr 2010 -latmin 70.50 -latmax 80.50 -lonmin 309.5 -lonmax 334.50
```

# Inputs and constraints

### Variables, models and ensemble members

These command line arguments are specified as lists in the format of `-arg arg1 arg2 arg3 etc`

Each model argument must be specified using the DRS format `<institution_id>.<source_id>`

The current version of the primavera-viewer package has been tested using six models at varying resolutions:
* MOHC.HadGEM3-GC31-LM
* MOHC.HadGEM3-GC31-MM
* MOHC.HadGEM3-GC31-HM
* CMCC.CMCC-CM2-HR4
* EC-Earth-Consortium.EC-Earth3
* ECMWF.ECMWF-IFS-LR

### Location constraints

The input location for the primavera-viewer tool can be one of two options:
* A single point is specified by a latitude and longitude coordinate (units of degrees North and degrees East respectively).
* A region of points defined by latitude and longitude boundaries using the same units. 

If no region is specified the operation simply defines the entire globe as the requested region.

At a specific point, the package extracts data from the nearest known point in each coordinate grid for each of the specified models. If a region of points is specified, the package extracts data from all points within the defined boundaries and produces an area average of the data.

### Statistical Analysis

A number of statistical analysis processes are available through the comparison tool. These consist of:

**annual_mean_timeseries:** a year-by-year mean of the constrained data

**monthly_mean_timeseries:** a month-by-month mean of the constrained data

**daily_mean_timeseries:** a day-by-day mean of constrained data

**daily_anomaly_timeseries:** difference between the day-by-day mean and the monthly mean spanning the time period

**monthly_mean_anomaly_timeseries:** difference between the month-by-month mean and the monthly mean spanning the time period

**monthly_maximum_anomaly_timeseries:** difference between the month-by-month maximum and the monthly mean spanning the time period

### Output options

The three options for the output are:
 
**netCDF:** a `.nc` file

**plot:** a plot of the requested analysis

**both:** a '.nc' file and a PNG plot