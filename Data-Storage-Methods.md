## Optimising netCDF processing times through data storage management

### PRIMAVERA data handling

The primavera-viewer tool is set up to handle large multi-dimensional netCDF datasets for models at varying spatial resolutions and as a result varying file sizes. The code base had been built to minimise runtime through the use of parallel processing techniques, with the goal of eventually moving towards a more interactive web-based operation. 

However, the structure and storage layout of the netCDF files have also been found to significantly limit processing times and tool operation. Rechunking PRIMAVERA datasets to appeal to a storage layout that suits a specific data access pattern, for example, a time series at a single spatial location, has been found to rapidly increase processing speeds.

For a detailed discussion on chunking netCDF files, why it matters and how general rechunking impacts processing times visit: 

https://www.unidata.ucar.edu/blogs/developer/entry/chunking_data_why_it_matters

https://www.unidata.ucar.edu/blogs/developer/entry/chunking_data_choosing_shapes

The above blog posts describes the use of a python script to find the optimal chunk shape required for an access pattern that is equally biased along any of a cube's three dimensions. 

Below are the general findings from some rechunking experiments with the primavera-tool.

### Chunking Experiments

For some basic runtime experiments using the primavera-viewer tool, 10 years worth of high resolution data from the HadGEM3-GC31-HM model for the r1i1p1f1 scenario was loaded in and processed (roughly 32 GB of data). The original data dimensions are 3600x768x1024 with the conventional chunking shape being contiguous in the spatial dimensions i.e. 1x768x1024.

The above blog posts describe the use of a python script to find the optimal chunk shape required for quick processing of any netCDF file assuming equal access pattern bias along any one of three dimensions. By specifying required chunk sizes (in Bytes), these optimal chunk shapes were used to rechunk the above data before the new accessing and processing times were recorded. 

The code used to find the optimal chunk shape for any given chunk size is found at: https://www.unidata.ucar.edu/blog_content/data/2013/chunk_shape_3D.py

Rechunking can be done on the linux command line using:

`$ nccopy -c time/<time_chunk>,lat/<lat_chunk>,lon/<lon_chunk> <infile> <outfile>`

Details of this operation can be found at: https://www.unidata.ucar.edu/software/netcdf/docs/netcdf_utilities_guide.html#guide_nccopy

Initial findings:

| Chunk Size | Chunk Shape | Processing Time (s) | Notes |
| ---------- | ----------- | ------------------- | ----- |
| Original yearly files  | 1x768x1024  | 250.3 | Conventional netCDF chunk shape favours spatial dimensions. Read access is slow for plotting a time series |
| Original concatenated file | 1x768x1024  | 244.1 | Concatenating before loading in data increases data processing times by minimal amount | 
| 4096 Bytes | 2x19x26 | 77.4 | Even a small change to the original chunk shape causes significant reduction in processing times |
| 8192 Bytes | 3x23x29 | 83.3 | Additional changes to chunk shape may not directly lead to reduced processing times |
| 16384 Bytes | 4x27x36 | 61.3 | Increasing the chunk sizes generally leads to a reduction in processing times |
| 1048576 Bytes | 34x76x101 | 51.4 | The largest chunk sizes show the significant time reductions |
| 2763360 Bytes | 90x76x101 | 51.9 |  Slightly increasing chunk size in time dimensions may reduce times further |
| 4194304 Bytes | 69x107x142 | 52.0 | Chunk sizes larger than 4 GB take a significantly longer time to rechunk than smaller sizes but overall lead to reduced processing times
| 3145728 Bytes | 1x768x1024 | 228.4 | Rechunking into the conventional format reverts back to original timings as expected |
| 1105920 Bytes | 360x768x1 | 44.8 | Rechunking favouring a contiguous time dimension shows the largest difference from the original
| 1474560 Bytes | 360x1x1024 | 43.9 | Changing single spatial dimension bias between latitude and longitude shows no change from above. Still considerably reduced processing times |
| 4179600 Bytes | 900x27x43 | 44.7 | Chunk shapes that minimise the spatial chunk size and maximise the temporal chunk size appear to be the optimal chunking pattern for the primavera tool (time series bias). Any larger chunking in the time dimension risks hugely increasing time taken to rechunk data. |

For optimising data processing with the primavera-viewer tool, the above findings point towards the usefulness of rechunking PRIMAVERA Project data in a form that is contiguous in the time dimension. Larger chunk sizes overall (maximised in the temporal and minimised in the spatial dimensions) appear to make processing up to 5 times faster.

However, given a function of the primavera-viewer tool permits regional means and bounded areas to be specified, this chunking structure may not be ideal for all cases and uses. Incorrect rechunking, not optimised for the access pattern required, may lead to considerable increases in timings. Generally, rechunking using the optimal chunk shape script above, specifying the input shape and a manageable chunk size, should lead to decreased processing times for any package that reads in and processes netCDF data.


### Database storage

A comparison between netCDF and other database storage techniques such as postgreSQL and NoSQL  is discussed in https://scholarworks.wmich.edu/cgi/viewcontent.cgi?article=1172&context=masters_theses. Conclusions imply that the differences in processing speed between each of the storage techniques are minimal and as a result, implementation of geospatial database storage for the primavera-viewer tool was not explored to a full extent.



