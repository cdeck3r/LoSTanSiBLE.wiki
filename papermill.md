# Automating Jupyter Notebooks 

[Jupyter notebooks](http://jupyter.org/) are a ubiquitous tool within data science activities. When it comes to production, these notebooks need to run unattended and repeatably using various sets of given parameters - in short: automated. However, there is an ongoing discussion on the use of jupyter notebooks for production system.  
I selected two recent op-eds with strong opposed opinions.

* [5 reasons why jupyter notebooks suck](https://towardsdatascience.com/5-reasons-why-jupyter-notebooks-suck-4dc201e27086) by Alexander Mueller (Former Lead Data Scientist @ Minodes, Founder of Hackerstolz)
* [Beyond Interactive: Notebook Innovation at Netflix](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233) by Michelle Ufford, M Pacer, Matthew Seal, and Kyle Kelley from the [Netflix Technology Blog](https://medium.com/@NetflixTechBlog)

Alexander emphasizes very good points from a software engineering perspective, e.g. the difficulty of using linters and powerful testing frameworks such as pytest with notebooks, the support by established IDEs, version control, or problems by non-linear cell based execution. On the other side, the Netflix article reports about the pervasive use of notebooks in their large scale data pipelines. They have created some tool support for parametrization, summarization and scheduling notebooks.

In the sections below, I report about my attempts for automating jupyter notebooks.

## pynb: Jupyter Notebooks as Python with embedded Markdown

I got to aware of [pynb](https://github.com/minodes/pynb) by Alexander's article. The idea is basically to describe a notebook in python instead of the jupyter's ipynb JSON format. pynb includes actually all the features I like about jupyter notebooks, but comes with the comfort of good code versioning and testing. 

pynb notebooks 
* can be plain python; therewith executable in lighter python environments.
* support parameters from CLI, which makes them easily scriptable.
* can be exported to jupyters ipynb format; and created from existing jupyter notebooks as well.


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