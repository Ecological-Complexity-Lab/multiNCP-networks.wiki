# Background for project:
Feeding an increasing human population while preventing biodiversity loss is a major global challenge, yet the effects of land conversion on species and the ecosystem services (ES) they provide are poorly understood. We used species-network data from an organic agroecosystem containing diverse habitats to simulate the effects of conversion from extensive to intensive non-organic crop production on multiple ES. Land conversion significantly reduced some ES (e.g., pollination) by up to 96\%, while others remained unaffected (e.g., recreational bird watching). However, indirect effects on ES-providing species, quantified by paths connecting ES-providers to other species, linearly declined, indicating latent effects of gradual habitat conversion. Comparison to a null model that controlled for the number of species lost revealed that species identity either mitigates or increases the land conversion effects, depending on the type of ES. Our results provide insights into the mechanisms underlying multiple ES loss in modified habitats.

# Folder breakdown:
* R - All used code.
* csvs - Every notable output saved as a csv.
* graphs- Every graph created as a part of this project.
* Extra_analysis- Previous analysis not used in the main manuscript.

# R (utility):
## functions
This file of the code contains functions used in more than one analysis. 
* The functions are organized by their main goal.
* Before every function there is an explanation of the intention of the function or what it calculates.  


# R (Data Processing):
All these files are involved in data cleaning and processing required for the main analysis. 

## 1. Abundances
In this file, we estimate species abundances and generate species and interaction lists from raw data.
***
## 2. Multi_object
In this file, we organize the information in a multilayer object. This allow us to organizes information such as the node list for each habitat, the edge list, and the attributes of nodes within each habitat.

***
## 3. Multilayer
This file turns the data into a multilayer object to organize the information, such as node list, edge list, and nodes' attributes per habitat. We **do not analyze** the network as multilayer.


***
