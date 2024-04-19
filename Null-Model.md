# Ideas

We want to test if the results are related to the identity of species we remove when converting habitats. We can test if the identity of species that are lost in each habitat after conversion affects the results or not. This null model maintains the number of species in the new habitat as in the original simulation.



1) Count species that are present in a specific habitat but absent in CP (number of species lost when we transform a specific habitat to CP in the original simulation). 

2) Start the simulation but, this time, we aggregate the habitats instead of replacing them. For example, when we transform the habitat WD to CP, it will be WD+CP. For those species new species in the habitat (those from CP), we modified the abundance according to the new area. If the abundance is lower than 1, the species goes extinct.

3) Remove randomly species in the new habitat (except crop species) to get the same number of species as in the original simulation. The number of species to remove is specified in the step 1.



To analyze the data, we will run the same model for each iteration. Then, we will compare the F-statistics of the management fixed factor in the observed network to the distribution of F-statistics generated using the simulated network. This will allow us to test if the fixed factor (management) changed according to the identity of species that went extinct in the land use change. Do it also for each combination (e.g., E-SE). Tested with a two tailed t test


 * Next steps: I am doing the interaction now.. but is it the correct way to test it?