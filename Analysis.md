

## Species level

1) We tested if the indirect importance of species on E(D)S changed according to the land use change and taxon (short_path_ave~management+taxon+ (1|node_id)). Land use change and taxon both affected the importance of species.

2) We tested if the most important species persist in the core across land use change. We used presence/absence of the top 25 species from the extensive scenario across land use change. (presence ~ management + ( 1| node_id), family = binomial(link="logit"), data = change_top_25_CP. The core of indirect important species is different between the Extensive and intensive scenario (CP and PP).