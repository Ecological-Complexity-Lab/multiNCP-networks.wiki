# Recommendation by the Subject Editor: 

Two reviewers and myself have now assessed the manuscript, we all agree that the manuscript is interesting. However, we all have major concerns about the methods used, including the data sampling and statistical approach. Both reviewers agreed the field sampling needs to be better described as does the limitation of the data. Similarly, both reviewers and myself found the results and statistical approach confusing. Reviewer 2 went further holding major concerns about the validity of using R2. These issues are nontrivial and if they can be addressed will most likely require a reanalysis of the data. For these reasons I recommend at this stage that the manuscript be rejected but with a possibility of re-submission to give the authors the time and possibility to address the issues presented in what is an interesting study.

**RE:** Thank you for the feedback. We have addressed the reviewers' comments, which indeed improved the quality of the manuscript. We present the point-by-point answers below.

# Reviewer 1:
The primary objective of this manuscript is to investigate the impact of geographical distance on the structure of a metacommunity. The authors leverage data from a prior study on pollination networks across five islands in the Canary archipelago. Employing a multilayer network framework, each island is treated as a distinct layer, allowing for an assessment of network structure. Specifically, the study examines multilayer-modularity to gauge similarity in module composition and its variation with inter-island distance. To unravel the mechanisms shaping network structure, the authors devise three null models, focusing on (1) species turnover, (2) interaction rewiring, and (3) local factors to elucidate the influence of distance on network configuration.

The methodology employed (a multilayer network approach) to test the hypothesis of distance decay -defined as a reduction in similarity in species composition and interactions with increasing distance between locations- in community structure can be regarded as innovative, although it may seem rather obvious. T**hat is, given that distance decay in species and interactions between islands in this system had already been evidenced (Trojelsgaard et al., 2015) it seems ‘logical’ that the farther apart two islands are the less modules they will share**. Besides this, the developed null models are suitable for testing the hypotheses underlying the observed patterns. 
However, my primary concern lies in the suitability of the island system chosen to test these hypotheses. I am skeptical about the inclusion of such diverse islands in the same multilayer network. 



Additionally, the sampling effort for the pollination networks used in the study was very low, with only 2 days of sampling at each site. This likely led to significant underestimation of the interlinks between layers (islands), as many species, especially pollinators, may have gone unnoticed during sampling. In essence, I question to what extent a poorly resolved network could influence modular dissimilarity and interlayer link weights. A discussion on this topic would have been highly beneficial.
Sites with significant differences among them can obscure important patterns. Therefore, combining data on pollinator visits from various sites, such as those in Tenerife island, may yield different results compared to analyses without data pooling. This aspect warrants analysis and discussion in the paper.


**RE:** Check sampling effort. The reviewer makes a valid point about examining the sampling effort. Despite the low sampling effort, the clear presence of distance decay in structure suggests a strong pattern signal. An increased sampling effort is likely to further accentuate the magnitude of this distance decay because it would enable detection of more interactions among rare species (refrence Vazquez and Nachu Chacoff), increasing the presence of local modules restricted in specific islands. This expectation is also supported by the geological differences among the Canary Islands. Their varied ages and sizes may have led to distinct coevolution and speciation processes, contributing to a high level of endemism and variations in species composition (references TrOjelsgaard et al., 2013; Ponisio et al., 2019).  We add a discussion regarding sampling effort in the lines X.

Regarding the formula used to calculate interlayer link weights, the classic formula is applied. However, shouldn’t you consider that islands further apart from each other share fewer species and interactions, leading to lower similarity values?

**RE:**

You found that the effect of species turnover on structure similarity depended on the trophic group, i.e. that pollinators were the driving force behind the distance decay. But, to what extent this is just due to the higher number of spp of pollinators compare to plants?

**RE:** He/She is right. We should clarify this in the text.

Figure 2 is confusing, and it references another figure without providing a corresponding number in the legend.

**RE:** Make the figure clearer and remove the reference.

Considering that this manuscript extends beyond methodological aspects, the discussion should also address island biogeography issues. Currently, the discussion is lacking in depth and somewhat repetitive. I believe addressing these points will enhance the quality of the paper.

**RE:** ADD TO THE DISCUSSION SOME OF THE POINTS ADDRESSED BY THE REVIEWER (SAMPLING EFFORT, SITES,ETC.)


# Reviewer 2:

Through an innovative approach, the authors present very interesting results that will certainly be an important contribution to the field. They showed that the turnover in pollinators and plants due to the distance among oceanic islands has profound impacts on plant-pollinator network structure. However, the article has important issues that need to be addressed before it is fit to be published. Generally, the method descriptions need to be improved, especially the field sampling description and the statistical analysis, and some of the methods used need to be changed. In that regard, the authors present excessive hypothesis tests with a myriad of p-values kinds, sometimes with opposing meanings, making the interpretation of the results very convoluted. In some instances, they practically ignore some of the p-values to draw conclusions based on differences that were not tested. **The main problems are the test of the relationships of the shuffled data with the distance, and the use of the difference in R² as the benchmark to test the difference between the observed data and the null models**. I argue that testing the effect of the distance in the shuffled data does not help to answer their questions, and by doing so and presenting the results it only confuses authors and the reader. **They only need to get the fitted parameters, to use as null models for the relationship between the observed data and the distance**. Furthermore, this comparison should not be done over the differences in R², since this statistic measures the variance of the data, not the effect size. By using R² the authors essentially showed that the different kinds of shuffling produce more or less variation in the data, which has nothing to do with their objectives. **Thus, I suggest using the difference in slope rather than R² to compare the observed relationship between modularity and distance with the null models.** Therefore, my suggestion is major revisions. Attached you will find the reviewed document with specific comments on the text.

