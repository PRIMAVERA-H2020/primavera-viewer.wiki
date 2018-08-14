# Using the package

### Information

The operation of this package requires arguments such as variables, timespan constraints and models etc to be compared to be specified on the command line. The data sources themselves must be linked to the the pathways defined in the package by a .json configuration file. 

### Producing a JSON configuration file

The JSON file relates the relevant source data directory structure to the that used in the primavera-viewer package. 

The conventional method for structuring PRIMAVERA data uses the CMIP6 Data Reference Syntax described in detail at https://docs.google.com/document/d/1h0r8RZr_f3-8egBMMh7aqLwy3snpD6_MrDz1q8n5XUk/.

An example for how to construct a .json configuration file is included in `primavera_viewer/EXAMPLES` directory of the package.

### Command line operations