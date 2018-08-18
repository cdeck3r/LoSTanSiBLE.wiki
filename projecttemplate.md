# Cookiecutter Project Template

I am a python novice and I did not know where to start until [cookiecutter](https://github.com/audreyr/cookiecutter) crossed my way. It is a command-line utility that creates projects from cookiecutters (project templates). E.g. Python package projects, jQuery plugin projects. 

## cookiecutter-pypackage

[repo](https://github.com/audreyr/cookiecutter-pypackage)

I _blindly_ kickstarted LoSTanSiBlE using this template. It worked well for me: I implemented the initial version of the [DepotManager](DepotManager) including some pytest. However, the focus was - as the name suggests - creating python packages. 

## cookiecutter-data-science

[repo](https://github.com/drivendata/cookiecutter-data-science)

I continued working on LoSTanSiBLE using this data science template. There are other listed on [audreyr site](https://github.com/audreyr/cookiecutter), in particular [one with the focus on docker](https://github.com/docker-science/cookiecutter-docker-science). IMHO, the cookiecutter-data-science template is best suited for my purpose. 

**Usage:**
```
make create_environment
```
It will create a virtualenv and install the dependencies from `requirements.txt` therein. For latter, the 'Makefile' mod I did in the `create_environment` target is required.

Below I listed some mods I did.

### Makefile

Note: call the help target to see all available targets and some doc contained in the Makefile.

```
make help

Available rules:

clean               Delete all compiled Python files
create_environment  Set up python interpreter environment
data                Make Dataset
freeze              freeze current venv
lint                Lint using flake8
requirements        Install Python Dependencies
sync_data_from_s3   Download Data from S3
sync_data_to_s3     Upload Data to S3
test                testing using pytest
test_environment    Test python environment is setup correctly
```

Using pure virtualenv and add the parameter `--always-copy`. 
Latter is required if a virtualenv is created on a windows shared directory.
```
## Set up python interpreter environment and install the requirements.txt
create_environment: test_environment requirements.txt
...
else
    @echo ">>> Create a new virtualenv for $(PROJECT_ENV)"
    test -d $(PROJECT_ENV) || virtualenv --always-copy -p $(PYTHON_INTERPRETER) $(PROJECT_ENV)
    $(PROJECT_ENV)/bin/pip install -Ur requirements.txt
    touch $(PROJECT_ENV)/bin/activate
    @echo ">>> New virtualenv created. Activate with:\nsource $(PROJECT_ENV)/bin/activate"
endif
```

Additionally, the following target freezes the current python environment
```
## freeze current python environment
freeze:
    source ${PROJECT_ENV}/bin/activate && ${PROJECT_ENV}/bin/pip freeze > requirements.txt
```

The following mod let flake8 behave like pyflakes, i.e. no code style checking.
```
## Lint using flake8
lint:
	flake8 --select F src
```

This adds testing via pytest to the Makefile. Currently, tox cannot be used, because there is no way to provide parameters to to for the creation of the virtualenv.
```
## testing using pytest
test:
	pytest -v -ra -rf -x
```