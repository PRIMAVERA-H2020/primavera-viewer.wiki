# Optimising netCDF processing times

## PRIMAVERA data handling

The primavera-viewer tool is set up to handle large multi-dimensional netCDF datasets for models at varying spatial resolutions and as a result varying file sizes. The code base had been built to minimise runtime through the use of parallel processing techniques, with the goal of eventually moving towards a more interactive web-based operation. 

However, the structure and storage layout of the netCDF files have also been found to significantly limit processing times and tool operation. Rechunking PRIMAVERA datasets to appeal to a storage layout that suits a specific data access pattern, for example, a time series at a single spatial location, has been found to rapidly increase processing speeds.

For a detailed discussion on chunking netCDF files, why it matters and how general rechunking affects processing times visit: 

https://www.unidata.ucar.edu/blogs/developer/entry/chunking_data_why_it_matters

https://www.unidata.ucar.edu/blogs/developer/entry/chunking_data_choosing_shapes

Below are the general findings from some rechunking experiments with the primavera-tool.

## Chunking Experiments

For some basic runtime experiments using the primavera-viewer tool, 10 years worth of high resolution data was used form the HadGEM3-GC31-HM model for the r1i1p1f1 scenario. This equated to roughly 32GB of data to be loaded in and processed. 
