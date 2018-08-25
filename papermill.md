# Automating Jupyter Notebooks using papermill

An [article on medium](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233) by Netflix introduced papermill. [Papermill](https://github.com/nteract/papermill) parameterizes, executes, and analyzes notebooks.

## Installation

Install procedure is straight forward using `pip install papermill`. However, in the context of my [containerized development environment](), installation in `virtualenv` fails. 

## Run Notebook using Papermill

```
export LC_ALL=C.UTF-8
export LANG=C.UTF-8

jupyter nbconvert --to notebook --execute "${SCRIPT_DIR}/install_papermill.ipynb"
papermill input.ipynb output.ipynb -p <par1_name> <par1_val> -p <par2_name> <par2_val> 
```

## Alternative Concept

In this concept a python script consumes command line parameters and writes a parameter file. 
Afterwards, the jupyter notebook consumes the parameter file.

1. Python wrapper taking the parameters and the notebook
1. Wrapper writes parameters into a configuration file
1. Notebook consumes configuration file and runs

Inspired by "Using built-in data structure" from https://hackernoon.com/4-ways-to-manage-the-configuration-in-python-4623049e841b