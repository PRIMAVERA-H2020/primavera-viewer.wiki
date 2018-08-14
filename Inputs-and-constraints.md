### Location constraints

The input location for the primavera-viewer tool can be one of two options:
* A single point is specified by a latitude and longitude coordinate (units of degrees North and degrees East respectively).
* A region of points defined by latitude and longitude boundaries using the same units. 

If no region is specified the operation simply defines the entire globe as the requested region.

At a specific point, the package extracts data from the nearest known point in each coordinate grid for each of the specified models. If a region of points is specified, the package extracts data from all points within the defined boundaries and produces an area average of the data.

### Statistical Analysis