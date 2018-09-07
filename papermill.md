# Automating Jupyter Notebooks 

[Jupyter notebooks](http://jupyter.org/) are a ubiquitous tool in almost all sorts of data science activities. When it comes to production, these notebooks need to run unattended and repeatably using various sets of given parameters - in short: _automated_. However, there is an ongoing discussion about the use of jupyter notebooks for production systems.  
I selected two recent op-eds with strong opposed opinions.

* [5 reasons why jupyter notebooks suck](https://towardsdatascience.com/5-reasons-why-jupyter-notebooks-suck-4dc201e27086) by Alexander Mueller (Former Lead Data Scientist @ Minodes, Founder of Hackerstolz)
* [Beyond Interactive: Notebook Innovation at Netflix](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233) by Michelle Ufford, M Pacer, Matthew Seal, and Kyle Kelley from the [Netflix Technology Blog](https://medium.com/@NetflixTechBlog)

Alexander emphasizes very good points from a software engineering perspective, e.g. the difficulty of using linters and powerful testing frameworks such as pytest with notebooks, the support by established IDEs, version control, or problems by non-linear cell based execution. On the other side, the Netflix article reports about the pervasive use of notebooks in their large scale data pipelines. They have created some tool support for parametrization, summarization and scheduling of notebooks.

In the sections below, I report about my attempts for automating jupyter notebooks. My basic requirements are summarized as follows:

* start with a jupyter notebook (for dev), but let the code run automated in a lighter (prod) python environment
* support parameters from CLI
* good code versioning, testing, collaboration capabilities
* make the code (re-)useable in established IDEs
* if necessary, return to jupyter and iterate the code therein before providing to the prod environment again
* minimize the manual effort adapting the notebook / code to run in jupyter (in dev) or plain python (in prod)

## pynb: Jupyter Notebooks as Python with embedded Markdown

I got aware of [pynb](https://github.com/minodes/pynb) by Alexander's article. The idea is basically to describe a notebook in plain python instead of the jupyter's ipynb JSON format. pynb includes actually all the features I like about jupyter notebooks, but comes with the comfort of good code versioning and testing. An exceptional feature is the that the python code can be exported back as jupyter notebook. 

pynb (python) notebooks 
* are in plain python; therewith executable in lighter environments without ipython.
* support parameters from CLI, which makes them easily scriptable.
* are in a round-trip format: they are created from existing jupyter notebooks; can be converted back in jupyter's ipynb format.

pynb sounds like the ideal solution for my basic requirements. However, here are the drawbacks I experienced:

* CLI parameter support requires to change the code to accept parameters in the `def cells(...)` function header and later on parameter assignment within the exported code. This is not fatal. However, when doing the round-trip, i.e. convert it back into jupyter and then again into pynb's format, the modification are partially gone; specifically the parameter declaration in the `cells(..)' function header.
* Running the code from CLI (using parameters) uses the pynb utility. It still has dependencies to ipython. 

My solution approach provides a novel CLI utility for pynb. It is independent from ipython and reduces the effort to provide pynb notebooks with CLI parameters. 

Read more on pynbcli.

## Automating Jupyter Notebooks using papermill

An [article on medium](https://medium.com/netflix-techblog/notebook-innovation-591ee3221233) by Netflix introduced papermill. [Papermill](https://github.com/nteract/papermill) parameterizes, executes, and analyzes jupyter notebooks.
I go into details about the usage, but beforehand I summarize my impressions.

### Light and Shadow

It is amazing what papermill can do. I love the CLI parameter support. Using papermill, one tags a cell as `parameters`. Afterwards, using the papermill utility on the CLI to run the notebook, it creates - during runtime - a new cell right after the `parameters`-tagged cell with a new set of parameter assignments fueled from the CLI. Virtually, it injects the parameters as new code - no manual code change required when running from CLI. As a result of the execution, papermill creates a new jupyter notebook with the injected parameters and the updated output cells containing the results; therefore documenting the run. A nice add-on is the capability to write and read records containing all provided parameters in the notebook file. Developers can further add their own data to this record and store and access relevant information for further processing. In this way, notebooks serve as data source for the next steps within the pipeline. 

Great! Story done... Not quite. Here are the drawbacks I noted. 

* Runtime: It takes more time to run a jupyter notebook than the code on the CLI. I believe, this can be reduced. However, it possibly requires additional manual effort, e.g. removing charts etc. As a consequence, we will loose some major advantages of using jupyter notebooks. 
* Dependencies to ipython: It is obvious as papermill modifies and runs jupyter notebooks. However, these dependencies add effort for creating and maintaining the prod environment. 
* Installation issues made it necessary for me to design a separate jupyter notebook to install papermill within virtualenv. Maybe, I am incapable. However, it adds to my remark on the maintenance effort of ipython dependencies. Below I comment on this situation and my solution in detail.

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

Inspired by ["Using built-in data structure"](https://hackernoon.com/4-ways-to-manage-the-configuration-in-python-4623049e841b). A concrete implementation can be found on [stackoverflow](https://stackoverflow.com/a/48414195).