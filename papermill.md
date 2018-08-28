# Automating Jupyter Notebooks 

There is an ongoing discussion on the use of jupyter notebooks for production. 

## pynb

tbd.

## Automating Jupyter Notebooks using papermill

An [article on medium](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233) by Netflix introduced papermill. [Papermill](https://github.com/nteract/papermill) parameterizes, executes, and analyzes jupyter notebooks.

### Installation

Install procedure is straight forward using `pip install papermill`. However, in the context of my [containerized development environment](devenv), installation in `virtualenv` fails. The reason is probably that the jupyter python environment and the virtualenv python environment do not smoothly work together. Running `papermill` in virtualenv will result in a `ipython_launcher not found`.

However, installing `papermill` in a jupyter environment results in a proper operation. A working procedure is therefore: installing first `papermill` in jupyter and afterwards run a jupyter notebook using `papermill`. The following jupyter notebook will install `papermill` in the appropriate environment.

```python
# file: install_papermill.ipynb
# Install a pip module in the current Jupyter kernel

import sys

try:
    import papermill as pm
except ImportError as err:
    print("Handling run-time error: ", err)
    print("Will now install missing module.")
    !{sys.executable} -m pip install papermill
```

### Run Notebook using Papermill

The following script installs first `papermill` in the jupyter kernel and afterwards runs another notebook using `papermill`.

```bash
#!/bin/bash

export LC_ALL=C.UTF-8
export LANG=C.UTF-8

jupyter nbconvert --to notebook --execute "${SCRIPT_DIR}/install_papermill.ipynb"
papermill input.ipynb output.ipynb -p <par1_name> <par1_val> -p <par2_name> <par2_val> 
```

## nb2py: Convert Jupyter Notebooks to Python

The idea is to convert notebooks into pure python and run them from the CLI. 
The default `nbconvert` tool generates code required to run using `ipython`. This is mainly due to jupyter magics which get converted into `get_ipython(). ...` calls. One of the most often found magics is probably `%matplotlib inline`. Running the generated code using regular python interpreter requires additional manual effort to remove those lines and add the matplotlib import with the appropriate backend or renderer. 

nb2py is a template for the `nbconvert` tool. Features are

* no-effect jupyter magics:  %matplotlib, system
* imports matplotlib at the beginning, SVG output
* removes papermill functionality and [incomplete] replaces it by surrogate

```
jupyter nbconvert --to python --template=nb2py.tpl <path-to-notebook>
```

`nb2py` script in repo: [source](https://github.com/cdeck3r/LoSTanSiBLE/tree/master/LoSTanSiBLE/src/nb2py)


## DIY Approach: Generate a parameter file

In this concept a python script consumes command line parameters and writes a parameter file. 
Afterwards, the jupyter notebook consumes the parameter file.

1. Python wrapper taking the parameters and the notebook
1. Wrapper writes parameters into a configuration file
1. Notebook consumes configuration file and runs

Inspired by "Using built-in data structure" from https://hackernoon.com/4-ways-to-manage-the-configuration-in-python-4623049e841b