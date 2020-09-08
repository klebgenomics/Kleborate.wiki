## Assembly quality metrics

The quality and completeness of Kleborate results depends on the quality of the input genome assemblies. We provide some basic assembly statistics (contig count, N50, largest contig size, detection of ambiguous bases) to help users understand their Kleborate results in the context of assembly quality, but we recommend users conduct more comprehensive QC themselves before running Kleborate (e.g. screen for contamination, etc).


## Species detection

Kleborate will attempt to identify the species of each input assembly. It does this by comparing the assembly using [Mash](https://mash.readthedocs.io/) to a curated set of _Klebsiella_ and other Enterobacteriaceae assemblies from NCBI, and reporting the species of the closest match. Kleborate considers a Mash distance ≤ 0.01 to be a strong species match. A distance of > 0.01 and ≤ 0.03 is a weak match and might indicate that your sample is a novel lineage or a hybrid between multiple _Klebsiella_ species.

Here is an annotated tree of the reference assemblies, made by applying the [FastME](https://academic.oup.com/mbe/article/32/10/2798/1212138) algorithm to pairwise Mash distances:
<p align="center"><img src="https://github.com/katholt/Kleborate/blob/master/images/species_tree.png" alt="Klebsiella species tree" width="90%"></p>

#### _K. pneumoniae_ species complex (KpSC)

Kleborate is designed for detailed genotyping of the well-studied _K. pneumoniae_ species complex (KpSC) labelled on the tree, which includes the seven species listed in the table below. These were previously considered as phylogroups within _K. pneumoniae_. We've included the phylogroup numbers in the table below for backwards compatibility with older literature, but these names are not used in the Kleborate output. 

See [this review](https://www.nature.com/articles/s41579-019-0315-1) for an overview of the species complex.

Note that the [[MLST]] scheme applies across the entire species complex.

| Species                                       | Kp phylogroup<sup>a</sup> | Kp phylogroup (alternative)<sup>b</sup> | Reference |
| --------------------------------------------- | ---------------------- | -------------------------------- | --------- |
| _K. pneumoniae_                               | Kp1                    | KpI                              | [Brenner, D.J. 1979 Int J Syst Evol Microbiol 29: 38-41](https://ijs.microbiologyresearch.org/content/journal/ijsem/10.1099/00207713-29-1-38) | 
| _K. quasipneumoniae_ subsp _quasipneumoniae_    | Kp2                    | KpIIa                            | [Brisse et al. 2014 Int J Syst Evol Microbiol 64:3146-52](https://ijs.microbiologyresearch.org/content/journal/ijsem/10.1099/ijs.0.062737-0#tab2) | 
| _K. quasipneumoniae_ subsp _similipneumoniae_   | Kp4                    | KpIIb                            | [Brisse et al. 2014 Int J Syst Evol Microbiol 64:3146-52](https://ijs.microbiologyresearch.org/content/journal/ijsem/10.1099/ijs.0.062737-0#tab2) | 
| _K. variicola_ subsp _variicola_                | Kp3                    | KpIII                            | [Rosenblueth et al. 2004 Syst Appl Microbiol 27:27-35](https://www.sciencedirect.com/science/article/abs/pii/S0723202004702349?via%3Dihub) (described as subsp _variicola_ in this paper) |
| _K. variicola_ subsp _tropica_            | Kp5                    | -                                | [Rodrigues et al. 2019 Res Microbiol ﻿S0923-2508:﻿30019-1](https://www.sciencedirect.com/science/article/pii/S0923250819300191?via%3Dihub) (described as subsp _tropicalensis_ in this paper) | 
| _K. quasivariicola_                           | Kp6                    | -                                | [Long et al. 2017 Genome Announc 5: ﻿e01057-17](https://mra.asm.org/content/5/42/e01057-17) | 
| _K. africana_                             | Kp7                    | -                                | [Rodrigues et al. 2019 Res Microbiol ﻿S0923-2508:﻿30019-1](https://www.sciencedirect.com/science/article/pii/S0923250819300191?via%3Dihub) (described as _africanensis_ in this paper) | 

<sup>a</sup> Kp phylogroup numbers as described in [Rodrigues et al. 2019](https://www.sciencedirect.com/science/article/pii/S0923250819300191?via%3Dihub)

<sup>b</sup> alternative (older) Kp phylogroup numbers as described in [Brisse et al. 2001](https://ijs.microbiologyresearch.org/content/journal/ijsem/10.1099/00207713-51-3-915#tab2) and [Fevre et al. 2005](https://aac.asm.org/content/49/12/5149) prior to the identification of _K. variicola_ subsp _tropica_, _K. quasivariicola_ and _K. africana_.

#### Rhinoscleromatis and Ozaenae
Two clonal sublineages of _K. pneumoniae_ also have subspecies names, due to their association with specific disease syndromes: _K. pneumoniae_ subsp. _rhinoscleromatis_ (cause of 'rhinoscleroma', a chronic granulomatous infection of the nose and upper airways of humans, typically K3 capsule) and _K. pneumoniae_ subsp. _ozaenae_ (cause of atrophic rhinitis or 'ozena', but also found colonising or infecting other sites, typically K5 or K4 capsule). However phylogenetically, these sit squarely within the general population of _K. pneumoniae_, and are best thought of as [clonal complexes within this species](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2656620/). Kleborate therefore reports these as _K. pneumoniae_ in the species column (on the basis of mash distances to the tree above), but will identify them based on MLST and annotate the subspecies in the 'MLST' column:

| ST | Species column | MLST column |
| --- | --- | --- |
| ST67 | _K. pneumoniae_| ST67 (subsp. rhinoscleromatis) |
| ST68 | _K. pneumoniae_| ST68 (subsp. rhinoscleromatis) |
| ST91 | _K. pneumoniae_| ST91 (subsp. ozaenae) |
| ST95 | _K. pneumoniae_| ST95 (subsp. ozaenae) |

#### Other _Klebsiella_ and Enterobacteriaceae

More distant _Klebsiella_ species (_oxytoca_, _michiganensis_, _grimontii_ and _aerogenes_) will be accurately identified by Kleborate, although please note that the diversity and relevance of _K. pneumoniae_ virulence factors in these species is not yet well understood.

Kleborate will also yield reliable species identifications across the family Enterobacteriaceae, as different species sometimes end up in _Klebsiella_ collections. These names are again assigned based on the clades in a Mash-based tree, but were not as carefully curated as the _Klebsiella_ species (so take them with a grain of salt).
