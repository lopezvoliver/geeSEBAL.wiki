The original version of [geesebal](https://github.com/gee-hydro/geeSEBAL) currently doesn't provide a way to install the package (there is no `setup.py`). 

This [geesebal fork](https://github.com/lopezvoliver/geeSEBAL/tree/serveronly)  provides [significant performance improvements](https://github.com/gee-hydro/geeSEBAL/pull/1) and includes a simple `setup.py` file. 

## Using pip
You can install this version using pip:

```bash
pip install "git+https://github.com/lopezvoliver/geeSEBAL@serveronly#subdirectory=etbrasil"
```

![install_geesebal](https://github.com/lopezvoliver/geeSEBAL/assets/14804652/c11c4a1c-60a6-4d5a-8f3d-3329dfa03a69)

## Using conda

You can also use pip within [conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) by adding the following lines to your [yml](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file) file:

```yml
  - pip
  - pip:
    - "git+https://github.com/lopezvoliver/geeSEBAL@serveronly#subdirectory=etbrasil"
```

A minimal complete example to install geesebal along with the [earthengine-api](https://github.com/google/earthengine-api) would be:

```yml
channels:
  - conda-forge
dependencies:
  - python=3.10
  - earthengine-api
  - pip
  - pip:
    - "git+https://github.com/lopezvoliver/geeSEBAL@serveronly#subdirectory=etbrasil"
```

Example: using [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html) to install the environment into a new `env` [subdirectory](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#specifying-a-location-for-an-environment):

```bash
mamba env create -f environment.yml --prefix ./env
```

![mamba_geesebal](https://github.com/lopezvoliver/geeSEBAL/assets/14804652/7464a1bd-a772-4d7a-aa99-db21819615b7)
