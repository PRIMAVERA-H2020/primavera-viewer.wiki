# Welcome to the primavera-viewer wiki!

The primavera-viewer packaged is used as an initial tool to compare multi-model multi-resolution global datasets from the EU Horizon 2020 PRIMAVERA Project. 

By specifying models and ensemble members to be compared the package will unify the datasets so and constrain at the requested location and over the required time period. The requested statistical analysis can be output as either a plot or a net_cdf file

## GETTING STARTED

**Clone the primavera-viewer repository locally using:**

`$ cd ~/path/to/directory/`

`$ git clone https://github.com/PRIMAVERA-H2020/primavera-viewer/`

### Conda environments

Export a Python 3 conda environment

An experimental Python 3 conda environment via NFS:
```
$ export PATH=/data/cr1/jseddon/software/conda/bin:$PATH`

$ . activate py3-6
```
An experimental Python 3 conda environment at JASMIN:
```
$ export PATH=/group_workspaces/jasmin2/primavera1/tools/miniconda2/bin:$PATH

$ . activate py3-6
```
### Pathways

The `PYTHONPATH` environment variable must include the primavera-viewer directory. Add this pathway using:

`$ PYTHONPATH=~/path/to/directory/primavera-viewer`

### Additional requirements

Iris (http://scitools.org.uk/iris/) package tested under Iris 2.1.


