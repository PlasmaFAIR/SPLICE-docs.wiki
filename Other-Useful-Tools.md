This page lists helpful tools that are adjacent to surrogate modelling, such as data analysis 
and plotting libraries.

## General number-crunching

- [xarray](https://docs.xarray.dev/en/stable/index.html): N-dimensional labelled data sets.
  Can also be used to read/write NetCDF files.
  - [sdf-xarray](https://github.com/PlasmaFAIR/sdf-xarray): An xarray plugin that allows you
    to read Epoch SDF files without using `sdf-helper`.
- [epydeck](https://github.com/PlasmaFAIR/epydeck): A package used to read and edit Epoch deck files
- [epyscan](https://github.com/PlasmaFAIR/epyscan): A package used to randomly sample a given set of parameters over a given range and create deck files and folders for each simulation

## Bayesian Methods

- [inference-tools](https://github.com/C-bowman/inference-tools): A toolkit developed at the
  YPI for analysing the results of Bayesian models. Contains a lot of useful plotting utilities.