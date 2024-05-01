
## Farm level

1) Text if the proportion of direct ES is retained across land use change. prop ~ management + services, family=beta_family(link="logit")

2) Text if the proportion of indirect effects on ES is retained across land use change. prop ~ management + services_to, family=beta_family(link="logit") 

3) Text if the amount of direct ES changes across land use changes. We did management:services + (1|node_id) for CP but we could run it for PP (management + (1|services) + (1|node_id) and also services were not significant. ratio_change ~ management:services + (1|node_id),family = Gamma(link = "log")






## Species level

1) We tested if the indirect importance of species on E(D)S changed according to the land use change and taxon (short_path_ave~management+taxon+ (1|node_id)). Land use change and taxon both affected the importance of species.

2) We tested if the most important species persist in the core across land use change. We used presence/absence of the top 25 species from the extensive scenario across land use change. (presence ~ management + ( 1| node_id), family = binomial(link="logit"), data = change_top_25_CP (we dropped taxon, not enough data and not significant).The core of indirect important species is not different between the Extensive and intensive scenario (CP and PP).

3) We tested if the most important species change its importance across land use change. We used shortest path average of the top 25 species from the extensive scenario as response variable and management as fixed with random species. short_path_ave~management+(1|node_id), family = Gamma(link = "log") (drop taxon because it's mot significant). The indirect importance of the species core change across land use to extensive. In CP, they tend to become less important and it is the opposite pattern in PP.