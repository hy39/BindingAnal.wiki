
This page is divided into 2 sections:
1. [Importing from antigenic_drift](https://github.com/hy39/BindingAnal/wiki/How-To-Use#importing-from-antigenic_drift)

2. [Running the codes](https://github.com/hy39/BindingAnal/wiki/How-To-Use#running-the-codes)



# Importing from antigenic_drift

Input files for our simulations are taken from simulation outputs of the [**antigenic_drift**](https://github.com/jameshay218/antigenic_drift/) repo.

This page continues from where we left off at the [antigenic_drift wiki](https://github.com/jameshay218/antigenic_drift/wiki/How-To-Use#exporting-output-to-Matlab). Replicate the same organization in both the `output` and `analysis`subfolders. We can leave them empty and proceed.

<p align="center">
  <img src="https://github.com/hy39/BindingAnal/wiki/images/import.png" height="250">
</p>






***

# Running the codes

## Adding folders to path

First, we need to include the `AutoSim` and `data` to Matlab's path.
<p align="center">
  <img src="https://github.com/hy39/BindingAnal/wiki/images/addToPath.png" height="300">
</p>

## AutoSim simulation 

The main script for running the viral phylogeny tree simulations is [autoSim.m](https://github.com/hy39/BindingAnal/blob/CityU/AutoSim/autoSim.m).

**List of parameters:**

> **numCases**: # of simulations (_Note: this follows from the # of outputs we got from antigenic_drift_)

> **infileVHeader**: header for binding avidity file, e.g. data\input\single_adaptive_high\004\voutput1. (_Note: we strictly follow naming conventions from antigenic_drift for ease of use_)

> **smpno**: # of samples taken for each phylogeny tree

> **starttime**: time at which samples start to be taken (unit is in days)

> **endtime**: time at which sampling stops (unit is in days)

> **infileHHeader**: header for binding avidity file, e.g. data\input\single_adaptive_high\004\hostKs. (_Note: we strictly follow naming conventions from antigenic_drift for ease of use_)

**Note:** one simulation takes more or less 5 minutes to complete.

Run the function `autoSim(numCases, infileVHeader, smpno, starttime, endtime, infileHHeader)` to start your desired simulation.


## Post-processing analyses

This step follows from the AutoSim simulation. There are 4 primary scripts here:

### 1. avgBinding.m
This function calculates the average binding avidity of internal & external nodes and the optimum binding avidity for each of the simulated tree.

**List of parameters:**

> **numCases**: # of simulations (Note: this follows from the previous step) 

> **infileV1**: filename of the first simulated tree in the previous step, e.g. data\output\single_adaptive_high\004\voutput1_1_tree_300_50_415_simple.mat (_Refer to your output folder for the exact filename_).

> **infileH1**: filename of the first simulated host binding in the previous step, e.g. data\output\single_adaptive_high\004\hostKs_1_binding.mat (_Refer to your output folder for the exact filename_).

Run the function `avgBinding(numCases, infileV1, infileH1)`.


### 2. calNetchargeDiffMatrix.m
This function calculates, for each node in the simulated trees, the difference between its binding avidity and its direct ancestor's.

**List of parameters:**

> **numCases**: follows that in avgBinding.m 

> **smpno**: follows that in autoSim.m 

> **infileV1**: follows that in avgBinding.m

> **infileH1**: follows that in avgBinding.m

Run the function `calNetchargeDiffMatrix(numCases, smpno, infileV1, infileH1)`.

### 3. plots.m
This script is to be run after running the previous two functions. It creates various plots for analysis, which includes mean binding avidity curves with their 95% confidence interval and depiction of selection, among others.

Set `dir` to be your desired directory.
<p align="center">
  <img src="https://github.com/hy39/BindingAnal/wiki/images/setDir.png" height="20">
</p>

### 4. pVals.m
This script calculates p-values for differences in binding avidity for internal and external nodes.

**List of parameters:**

> **dir**: desired directory.

> **threshold**: the threshold beyond which we deem that the change in binding avidity is significant.

> **numCases**: follows that in avgBinding.m 
<p align="center">
  <img src="https://github.com/hy39/BindingAnal/wiki/images/pVal.png" height="80">
</p>

