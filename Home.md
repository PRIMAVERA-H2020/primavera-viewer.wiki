# Welcome to the primavera-viewer wiki!

The primavera-viewer packaged is used as an initial tool to compare multi-model multi-resolution global datasets from the EU Horizon 2020 PRIMAVERA Project. 

## GETTING STARTED

**STEP 1:** Clone the primavera-viewer repository locally using

`cd ~/path/to/directory/`

`git clone https://github.com/PRIMAVERA-H2020/primavera-viewer/`

### Conda environments

**STEP 2:** Export a Python 3 conda environment

An experimental Python 3 conda environment via NFS:

export PATH=/data/cr1/jseddon/software/conda/bin:$PATH

. activate py3-6

An experimental Python 3 conda environment at JASMIN:

export PATH=/group_workspaces/jasmin2/primavera1/tools/miniconda2/bin:$PATH

. activate py3-6

The `PYTHONPATH` environment variable must include the primavera-val directory. Add this to the pathway using:

`PYTHONPATH=~/path/to/directory/primavera-viewer`

## USING THE PACKAGE 






#### Requires

Iris (http://scitools.org.uk/iris/) Tested under Iris 2.1.

#### Environment Variables

The `PYTHONPATH` environment variable must include the primavera-val directory.