
# Datasets

The dataset that is imported from [**antigenic_drift**](https://github.com/jameshay218/antigenic_drift/tree/CityU) and subsequently used for simulations in the paper "Short-sighted evolution of influenza cellular receptor binding in human populations" can be found [here](https://www.dropbox.com/home/YuanGroup/shared_data/antigenic_drift/bindingavid/outputs/single_adaptive_high/005).

Parameters used for AutoSim are as follows:

>     numCases = 200
>     smpno = 300
>     starttime = 50
>     endtime = 600

The resulting output folder is labeled as `/output/single_adaptive_high/005`.

Simulated trees can be found [here](https://www.dropbox.com/home/YuanGroup/shared_data/BindingAnal/output/single_adaptive_high/005).



# Figures and Tables

Figure S4 in the manuscript is taken from the tree `voutput1_3_tree_300_50_600_simple.mat`.

Figures 8 & 9 are obtained by running `avgBinding()` and `calNetchargeDiffMatrix()`, followed by `plots.m`. 
Parameters used are as follows:

>     numCases = 200 
>     smpno = 300
>     infileV1 = data\output\single_adaptive_high\005\voutput1_1_tree_300_50_600_simple.mat
>     infileH1 = data\output\single_adaptive_high\005\hostKs_1_binding.mat

Table S3 is then obtained by running `pVals.m` afterwards with the following parameters:

>     dir = data\analysis\single_adaptive_high\005\ 
>     threshold = 0.3 
>     numCases = 200 




