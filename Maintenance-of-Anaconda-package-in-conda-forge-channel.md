### Introduction

[Conda](https://docs.conda.io/en/latest/) is an open source package management system and environment management system that runs on Windows, macOS and Linux.

[conda-forge](https://github.com/conda-forge) is a GitHub organization containing repositories of conda recipes. With help of AppVeyor, Azure Pipelines, CircleCI and TravisCI, each repository, also known as a feedstock, automatically builds its own recipe in a clean and repeatable way on Windows, Linux and OSX.  
The built distributions are uploaded to [conda-forge](http://anaconda.org/conda-forge) channel of `Anaconda cloud` and can be installed with [conda](http://conda.pydata.org/docs/intro.html).  

Minimal `conda` distribution is called `Miniconda` and can be installed from [there](https://docs.conda.io/en/latest/miniconda.html).  
To install a `dvc` package into an existing conda environment:
```
conda install -c conda-forge dvc
```

### DVC feedstock maintenance

As any other `conda-forge` channel's package `dvc` has its own [git feedstock repository at Github](https://github.com/conda-forge/dvc-feedstock).

[meta.yaml](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml) describes `recipe` to allow ci tools build and maintain the package.  
Recipe for `DVC` uses `PIP` as [source](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml#L9). `conda-forge`'s scripts [automatically notify](https://github.com/conda-forge/dvc-feedstock/pull/6) feedstock's maintainers about new `dvc` version availability in `PIP`. 

To update `DVC` dependencies it's required to keep in sync list of [run/requirements](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml#L22) in `meta.yaml` recipe file.
In case of new changes in `meta.yaml` [build number](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml#L13) should be increased. If new package version was released [build number](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml#L13) should be reset to `0` and [version](https://github.com/conda-forge/dvc-feedstock/blob/master/recipe/meta.yaml#L6) should be updated.

To build and test recipe locally it's possible to install [conda-build](https://anaconda.org/conda-forge/conda-build) package and run `conda-build ./` under feedstock's local clone directory.

`conda-forge` feedstock keeps range of automatically generated build scripts from `meta.yaml`'s content. Feedstock maintainers should keep build scripts up to date with `conda-forge` infrastructure. `conda-smithy` tool helps to regenerate build scripts files locally by running `conda smithy rerender` under feedstock's local clone directory.

### Useful links

- [Feedstock updating](https://github.com/conda-forge/dvc-feedstock/blob/master/README.md#about-conda-forge)
- [Feedstock rerendering](https://conda-forge.org/docs/maintainer/updating_pkgs.html#rerendering-feedstocks)
- [Adding new packages to conda-forge](https://conda-forge.org/docs/maintainer/adding_pkgs.html#)