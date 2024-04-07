# Null Model
We created the null model to test if the land use conversion from extensive to intensive is not random.
In the original simulation, species go extinct when we transform habitats. In this null model, we remove randomly the same number of species. This will allow us to test if the pattern of species removal in the simulation is random.

Steps:

1) Removal of species: We randomly remove species from the habitat to be transformed according to the number of species lost in the original simulation. For example, if 20 species went extinct when transformed from Woodland to permanent pasture habitats, then we remove 20 species at random. In the case of land use change from extensive to intensive crop production, we first replace random species from the habitat to be transformed with crop species because the main purpose is to increase crop production. Then we remove the difference at random.

2) Modify abundances (for intensive crop production land use change): After replacing random species with crop species in the new habitat, we modified their abundances according to the new area.

3) Build the network: we aggregated the habitats to create the network. During this step, we add the abundance of the same species across habitats.