# Background for project:
Biodiversity underpins ecosystem processes and services, described in policy terms as nature's contributions to people (NCP). Agricultural expansion is a leading cause of biodiversity loss, yet how land conversion affects multiple NCPs through direct species losses and cascading interaction effects remains poorly understood. Here, we develop a network-based framework to simultaneously quantify the direct and indirect effects of agricultural land conversion on multiple NCPs using an empirical multi-interaction network from an organic farm in southwest England. By simulating a gradual transition from extensive organic to intensive non-organic management, we assess how species and interaction loss shape seven NCPs. Cascading indirect effects propagating through disrupted ecological networks were the primary drivers of changes in NCPs, particularly impacting pollination, pest control, and cultural contributions. However, the effects differed among NCPs. Null model analyses reveal that NCP losses are driven disproportionately by the identity of species lost, rather than by richness alone. Our findings demonstrate that indirect interactions play a central role in maintaining multifunctional agroecosystems, and that their erosion under land-use change amplifies trade-offs among NCPs. Incorporating network structure into land management strategies is therefore essential to inform strategies for reconciling food production with biodiversity conservation.

# Folder breakdown:
* R - All used code.
* Data - The folder contains notable outputs saved as CSV files, raw data used in the project (stored in the Raw_data folder), and information extracted from repositories and used in the project (stored in the Repositories folder)
* Graphs - Every graph created as a part of this project.

# R (utility):
## functions.R
This file of the code contains functions used in more than one analysis. 
* The functions are organized by their main goal.
* Before every function there is an explanation of the intention of the function or what it calculates.  


# R (Data Processing):
All these files are involved in data cleaning and processing required for the main analysis. 

## 1_Abundances.r

### Description
In this file, we estimate species abundances and generate species and interaction lists from raw data.

### Inputs
`Data/Raw_data/PLANT_HABITAT3.csv`: this file contains information on plant abundances in each habitat. See more information in 'Data' section.

`Data/Raw_data/nore2.csv`: this file contains information on the interaction between species, abundances of the upper trophic group in each habitat and month (scaled up to the area of transect). See more information in 'Data' section.

### Outputs
`Data/species_abundances.csv`: the species' abundance per habitat.

`Data/elist_nore.csv`: a list of interactions between species in each habitat.

`Data/nodes.csv`: a list of species in the farm.

***
## 2_Multi_object.r
In this file, we organize the information into a multilayer object. This allows us to structure data such as the node list for each habitat, the edge list, and the attributes of nodes within each habitat.

### Inputs
`Data/elist_nore.csv`: the processed data output from 1_Abundances.r script.

`Data/nodes.csv`: the processed data output from 1_Abundances.r script.

`Data/Raw_data/service_edgelist.csv`: this file contains raw information on the potential ecosystem (dis)services provided by species. See more information in 'Data' section.

### Outputs
`Data/Norwood_farm.RData`: This multilayer file includes the following: a list of species in the farm with their attributes ('nodes'), a list of habitats ('layers'), a list of interactions between species in each habitat ('extended' and 'extended_id'), and a list of species in each habitat ('state_nodes').

***
## 3_Biomass.r
In this file, we assign biomass to species using information from databases and literature. The list of databases and references is detailed in Appendix S1.

### Inputs
`Data/Norwood_farm.RData`: the processed data output from 2_Multi_object.r script.


### Outputs
`Data/biomass.csv`: a list of species in the farm along with their biomass.


***

# R (Main):
All these files are involved in the main analysis and output visualization. 

## 4_Land_conversion_simulation.r

### Description
In this file, we simulate land conversion from extensive organic to intensive non-organic crop production, estimating the provision of ecosystem services and the proportion retained after conversion.

### Inputs
`Data/species_abundances.csv`: the processed data output from 1_Abundances.r script.

`Data/Raw_Data/habitatarea.csv`: contains information on the area of each habitat.

`Data/Norwood_farm.RData`: the processed data output from 2_Multi_object.r script.

`Data/biomass.csv`: the processed data output from 3_Biomass.r script.

### Outputs
`Data/Land_use_state_nodes.csv`: contains information on species' abundance and taxon in each land management scenario.

`Data/Land_use_edgelist.csv`: a list of interactions between species in each land management scenario.

`Data/Land_use_dir_ES.csv`: contains information on the direct provision of ecosystem services for each land management scenario.

`Data/Land_use_ind_ES.csv`: contains information on the indirect effects on ecosystem services for each land management scenario.

## 5_Null_model.r

### Description
In this file, we develop a null model where the same number of species are removed during land conversion as in the original simulation, but randomly. This scrip also includes the calculation of Z-scores.

### Inputs
`Data/Norwood_farm.RData`: the processed data output from 2_Multi_object.r script.

`Data/species_abundances.csv`: the processed data output from 1_Abundances.r script.

`Data/Raw_Data/habitatarea.csv`: contains information on the area of each habitat.

`Data/biomass.csv`: the processed data output from 3_Biomass.r script.

`Data/Land_use_state_nodes.csv`: the processed data output from 4_Land_conversion_simulation.r script.

`Data/Land_use_edgelist.csv`: the processed data output from 4_Land_conversion_simulation.r script.
 
### Outputs
`Data/state_node_sim_CP.csv`: contains information on species' abundance and taxon in each land management scenario in the empirical and randomized networks.

`Data/edge_list_sim_CP.csv`: a list of interactions between species in each land management scenario in the empirical and randomized network.

`Data/z_score_dir_ES_CP.csv`: contains information on Z-scores for the proportion of direct ecosystem retained.

`Data/z_score_amount_ES_CP.csv`: contains information on Z-scores for the relative change in the amount of ecosystem provided.

`Data/z_score_ind_ES_CP.csv`: contains information on Z-scores for the proportion of indirect effects on ecosystem servoces retained.


## 6_Sps_indirect_contribution.r

### Description
In this file, we estimate the indirect contribution of species to ecosystem service provision in each land management and test how land conversion affect it. This script also includes the analysis of core species.

### Inputs
`Data/Norwood_farm.RData`: the processed data output from 2_Multi_object.r script.

`Data/Land_use_edgelist.csv`: the processed data output from 4_Land_conversion_simulation.r script.

### Outputs
`Data/Land_use_shortpath.csv`: contains information on species' shortest path to ES-provider species.

## 7_Graph_networks.r

### Description
In this file, we created the figures 2 used in the manuscript. 

## 8_Graphs.r

### Description
In this file, we created the figures 3-6 used in the manuscript. 

## 9_Extra_anaysis.r

### Description
In this file, we checked whether the proportion of 1st- and 2nd-order effects on NCP provision retained after land conversion follows the same pattern.


