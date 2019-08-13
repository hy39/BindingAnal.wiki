
The branch CityU is an extension of the master branch as of July 2019.

This page contains information pertaining to the CityU branch of this repository.


# Context
Codes in the master branch run a variety of functions. Among them is the simulation of viral phylogeny tree, which is then followed by plotting the binding avidity of internal and external nodes of the simulated tree. A major limitation of the code structure is that data need to be manually moved from one folder to the other, thus making the codes unsuitable for large-scale, automatic simulations.

Consequently, changes made from those codes are uploaded as this branch. In particular, this branch deals with enabling large-scale, automatic simulations of viral phylogeny trees and the subsequent analyses. Codes that are not associated to this end have been left as they are.

This page outlines the following aspects:

1. [Revised file structure](#Revised-file-structure)

2. [Simulating new scenarios](#Simulating-new-scenarios)

3. [Parameters and simulation settings used](#Parameters-and-simulation-settings-used)



# Revised file structure
There are two new folders: AutoSim and data.
* `AutoSim` contains all scripts and codes required to run the simulations and analyses.
* `data` stores input, output, and analysis results, each organized into their own subfolders. 

![screenshot coming soon](-)


# Simulating new scenarios
* Importing input data from antigenic_drift

  ![screenshot coming soon](-)

* Running the codes
  * AutoSim simulation 

  ![screenshot coming soon](-)

  * Post-processing analyses

  ![screenshot coming soon](-)


# Parameters and simulation settings used
### Default parameters
>     numCases = 200 (Note: this follows from the # of simulations conducted in BindingAvid) 
>     smpno = 300 (stands for sample #)
>     starttime = 50
>     endtime = 415

### Parameters used for simulation(s) on manuscript

* single-adaptive-high
>     numCases = 200 (Note: this follows from the # of simulations conducted in BindingAvid) 
>     smpno = 300 (stands for sample #)
>     starttime = 50
>     endtime = 600

* single-adaptive-high-custom2
>     numCases = 200 (Note: this follows from the # of simulations conducted in BindingAvid) 
>     smpno = 300 (stands for sample #)
>     starttime = 50
>     endtime = 750

