## Multi-locus sequence typing (MLST)

Genomes identified by Kleborate as belonging to the _K. pneumoniae_ species complex are subjected to MLST using the 7-locus scheme described at the [_K. pneumoniae_ BIGSdb hosted at the Pasteur Institute](http://bigsdb.pasteur.fr/klebsiella/klebsiella.html). Note that this scheme is not specific to _K. pneumoniae sensu stricto_ but covers the whole [_K. pneumoniae_ species complex](https://github.com/katholt/Kleborate/wiki/Assembly-quality-and-species-detection#klebsiella-species). 

A copy of the MLST alleles and ST definitions is stored in the [data directory](https://github.com/katholt/Kleborate/tree/master/kleborate/data) of this repository. See [here](https://github.com/katholt/Kleborate/wiki/Installation/_edit#updating-the-mlst-database) for instructions on how to update the MLST database in your copy of Kleborate.

The sublineage corresponding to ST67 and ST68 is known as _K. pneumoniae_ subsp. _rhinoscleromatis_ because it causes rhinoscleroma, a chronic granulomatous infection of the nose and upper airways of humans. To alert users to this, when ST67 and ST68 is detected by Kleborate this is reported in the ST column as 'ST67/68 (subsp. rhinoscleromatis)'.

Notes on Kleborate's MLST calls:
* Kleborate makes an effort to report the closest matching ST if a precise match is not found.
* Imprecise allele matches are indicated with a `*`.
* Imprecise ST calls are indicated with `-nLV`, where n indicates the number of loci that disagree with the ST reported. So `258-1LV` indicates a single-locus variant (SLV) of ST258, i.e. 6/7 loci match ST258.

*Note that allele definitions for ST1047 and ST1078 were changed in the MLST database in February 2018, and these new allele combinations are incorporated in Kleborate since v0.4.0. This is highly unusual and other allele and ST assignment should be stable across versions.*

|allele         |ST1047 old     |ST1047 current |ST1078 old     |ST1078 current |
| ------------- | ------------- |---------------|---------------|---------------|
|_gapA_         |10             |2              |16             |4              |
|_infB_         |20             |1              |18             |5              |
|_mdh_          |1              |2              |1              |1              |
|_pgi_          |1              |20             |76             |3              |
|_phoE_         |9              |7              |47             |12             |
|_rpoB_         |11             |1              |1              |4              |
|_tonB_         |14             |4              |124            |46             |