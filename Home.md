Welcome to the BindingAnal wiki! <br/>
We have developed a package to analyze influenza receptor binding evolution in a human population. Please read the Background first and then read the Basic flow.

**Functions**\
This document describes the system design and program flow in the BindingAnal package to perform analysis of the binding avidity/immune escape hypothesis. The package aims to: <br/>
1) compare net charge with empirical receptor binding \
2) perform phylogenetic tree analysis using the New York (NY) data set (from 1993-2006)\
3) plot viral phylogenies and binding avidity evolution using model simulated data \
4) plot changes in the reproductive number across viral phylogenies using model simulated data \
<br/>
The functions and the corresponding subfolders are described in Fig1. Model simulated data was performed using another [antigenic_drift](https://github.com/jameshay218/antigenic_drift/) package.  

<p align="center">
  <img src="images/general_functions.png" height="600">
  _Fig1, general functions of this package. Boxes show directory names._
</p>

**Netcharge Comparison**\
We first collected 74 influenza mutants with experimentally confirmed receptor binding avidity changes using the same RDE binding assay. All the receptor binding effects of single amino acid changes were calculated as log BAct(Mutant)/BAct(Wild Type). Among them, 53 mutants had single amino acid substitutions compared to the wild type PR8 strain. In the remaining set, 20 had double amino acid substitutions. We calculated the binding effect as the ratio of binding avidity between the strains with 2 substitutions and those with 1 substitution (wild type). Similarly, for the mutant with 3 substitutions (only 1 strain), the wild type was the strain with the first 2 substitutions. We thus obtained the receptor binding effect of 74 single amino acid changes. These 74 mutants were stored in the data source file "validate_netcharge_74.xlsx".   

**Phylogenetic Analysis**\
Fig2, the flow of generating phylogenetic trees from the NY data set. 
<p align="left">
  <img src="images/tree_flow.png" height="600">
</p>
We collected 686 full-length influenza A/H3N2 HA sequences isolated between 1993 and 2005. Changes in net charge were estimated by summing the total number of positively charged amino acids minus the number of negatively charged amino acids. The reconstructed phylogenetic tree including inferred ancestral nodes was saved in the data source file [hm_h3n2_ny_dna_beast_1993.alltraits.nx.mcc.(time).trees](https://github.com/hy39/BindingAnal/tree/master/ParseTree/mat/Mparsetree/dat/ancestor_20130713/hm_h3n2_ny_dna_beast_1993.alltraits.nx.mcc.(time).trees).\  

Following the above approach, we aim to reproduce main text Figure 3. Phylogenetic analysis of cellular receptor binding avidity. (A) The maximum clade credibility (MCC) tree for the H3N2 viral isolates from New York State, with HA net charge values mapped onto all inferred internal nodes and all observed external nodes. Numbers next to the bracketed clades denote the #NGS group. (B) Viral net charge dynamics over time. Each point represents a node from (A) and is colored by whether it is classified as an internal trunk node (red circle), an internal non-trunk node (blue dot), or an external node (green x).\ 

**Branches**\
Two branches are currently used: master and CityU. master branch contains the original codes to perform the above functions. CityU branch contains the codes to generate some new figures using few hundreds simulation results. 
<br/>
(Note:For information on the CityU branch, please visit its wiki page in sidebar.)



