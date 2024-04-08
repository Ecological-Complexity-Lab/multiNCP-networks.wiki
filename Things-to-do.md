To do (soon): 



- Null model: randomly remove same number of species in each trophic group when simulate land use change. Find a way to create a vector containing the degree of the species removed.

1) First version: removing species randomly without considering trophic groups. Crops are not removed (in the crop treatment).

2) Second version: removing species randomly considering trophic groups. Crops are not removed (in the crop treatment).

Code (not finished): to estimate the loss of species according to trophic group. Hacerlo para cada transformation.

-------------------------------
# remove interactio where one partner have less than 1 indidivual (threshold)

new_habitats_ab_rem<- new_habitats_ab %>% filter(ab_node_from >=1 & ab_node_to >=1)


## -- create vector indicating species lost  of each trophic group when transforming to CP

#species in the new habitat
sp_MH_NH <- new_habitats_ab_rem %>%select(habitat,node_from,node_to) %>% group_by(habitat) %>% 
  gather("type","node_id",2:3) %>% select(habitat, node_id) %>% unique() %>% 
  mutate(habitat = case_when (
    habitat == 13 ~ "MH",
    habitat == 14 ~ "NH"
  ))
sp_MH<-sp_MH_NH %>% filter(habitat=="MH")
sp_NH<-sp_MH_NH %>% filter(habitat=="NH")

#species lost from the new habitat
sp_lost_MH <- Norwood_farm$state_nodes %>% select(layer_name,node_id) %>% 
  filter(layer_name == "MH") %>% #species in the original habitats
  mutate(tot_sp = nrow(.)) %>% 
  filter(!node_id %in%sp_MH$node_id)

sp_lost_NH <- Norwood_farm$state_nodes %>% select(layer_name,node_id) %>% 
  filter(layer_name == "NH") %>% #species in the original habitats
  filter(!node_id %in%sp_NH$node_id)

#Rbind everything and use this code
%>% 
                left_join(Norwood_farm$nodes[,c(1,3)], by ="node_id") %>% #add information of taxon
                group_by(layer_name,taxon) %>% summarise(Number = n())

------------------

Raw data:

- change services_edgelist for the file: phy_node_atr_tax_es. explain how we assign ES (pest, etc..)
