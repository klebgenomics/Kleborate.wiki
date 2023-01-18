Kleborate examines five key acquired virulence loci that are associated with invasive infections and are found at high prevalence among hypervirulent _K. pneumoniae_ strains: the siderophores yersiniabactin (_ybt_), aerobactin (_iuc_) and salmochelin (_iro_), the genotoxin colibactin (_clb_), and the hypermucoidy locus _rmpADC_. Each of these loci comprises multiple genes and will only be reported if >50% of the genes are detected. We also screen for the alternative hypermucoidy marker gene _rmpA2_.

When the _ybt_, _clb_, _iuc_, _iro_ or _rmpADC_ loci are detected Kleborate will:
* Call a sequence type using the same logic as for [7-gene MLST](https://github.com/katholt/Kleborate/wiki/MLST)
* Report the phylogenetic lineage associated with each sequence type, as outlined below and detailed in the corresponding papers
* Report the structural variant of the mobile genetic element that is usually associated with that phylogenetic lineage (for _ybt_ and _iuc_ only)

The _ybt_, _clb_, _iuc_, _iro_ and _rmpADC_ locus-specific ST schemes are defined in the _K. pneumoniae_ [BIGSdb](http://bigsdb.pasteur.fr/klebsiella/klebsiella.html).


#### Notes on virulence allele reporting:

Virulence alleles are treated in the same way as [[MLST]] alleles:
* In order to consider a BLAST hit, it must exceed both 80% identity and 40% coverage (adjustable via the --min_spurious_identity and --min_spurious_coverage options).
* Hits that fail to meet 90% identity and 80% coverage (adjustable via the `--min_identity` and `--min_coverage` options) are reported in the `spurious_virulence_hits` column but not used for sequence typing.
* Imperfect hits (either <100% identity or <100% coverage) are reported with a `*`. E.g. `15*` means that no perfect match was found but the closest match is allele 15.
* Kleborate will next translate the hit into amino acid sequence and look for truncations (expressed as % amino acid length from the start codon). If the result is less than 90%, it is added to the result (e.g. `15*-42%`).

#### Notes on virulence sequence type reporting:  
* Virulence locus STs are only reported if >50% of the genes in a locus are detected (e.g. at least 6 of the 11 _ybt_ locus genes are required to report a _ybt_ ST).
* If <50% of the genes in a locus are detected, Kleborate reports the ST as `0` and the lineage as `-`.
* If <100% but >50% of the genes in a locus are detected, Kleborate will report the locus as (incomplete), along with the closest matching ST and its corresponding phylogenetic lineage. E.g. if only 7 of the 11 _ybt_ genes are detected, this will be reported as `ybtX; ICEKpX (incomplete)`.
* For genomes with multiple copies of a virulence locus (e.g. a strain that carries ICE<i>Kp1</i> and the KpVP-1 plasmid will have two copies of _iro_ and _rmp_), Kleborate will report and assign a ST or closest matching ST to each of these virulence loci provided that the locus is relatively intact in the genome (i.e. >50% of the genes in a locus are present on a single contig) and according to the above criteria.  

## Yersiniabactin and colibactin (primarily mobilised by ICE<i>Kp</i>)

We previously explored the diversity of the <i>K. pneumoniae</i> integrative conjugative element (ICE<i>Kp</i>), which mobilises the yersiniabactin locus _ybt_, using genomic analysis of a diverse set of 2498 _Klebsiella_ (see [this paper](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000196)). Overall, we found _ybt_ in about a third of all _K. pneumoniae_ genomes (and _clb_ in about 14%). We identified 17 distinct lineages of _ybt_ (see figure) embedded within 14 structural variants of ICE<i>Kp</i> that can integrate at any of four tRNA-Asn sites in the chromosome. Based on this analysis, we developed a MLST-style approach for assigning yersiniabactin sequence types (YbST) and colibactin sequence types (CbST), which is implemented in Kleborate. 

The allele databases and schemes were updated in June 2021 following inspection of 250 genomes for which Kleborate had identified putative novel ybt sequence types/lineages (unpublished). This update included the addition of 11 novel ybt lineages and 8 novel ICE<i>Kp</i> variants for yersiniabactin, increasing the total number of ybt lineages from 17 to 28 and ICE<i>Kp</i> variants from 14 to 22 (see figure below). Annotations for all reference ICE<i>Kp</i> sequences are available in the ICE<i>Kp</i> references folder in the data directory.

* Three of the 28 _ybt_ lineages were associated with three lineages of colibactin, with which they are co-located in the same ICE structure designated ICE<i>Kp10</i>: _ybt 12_ with _clb 1_, _ybt 1_ with _clb 2_ (previously defined as _clb 2A_ in Lam et al. 2018), _ybt 17_ with _clb 3_ (previously defined as _clb 2B_ in Lam et al. 2018) 
* One ICE structure (ICE<i>Kp1</i>) carries a variant of the salmochelin synthesis locus _iro_ (_iro3_) and _rmpADC_ hypermucoidy lineage 3 (_rmp3_; see below for more detail) in addition to _ybt_ lineage 2 (_ybt 2_). 
* Additionally, one lineage of _ybt_ is plasmid-encoded (_ybt 4_). 

ICE<i>Kp</i> is occasionally found in other species within the KpSC, and even in other genera of Enterobacteriaceae (see [original paper](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000196)), however most of the known variation included in the database is derived from _K. pneumoniae_.

<p align="center"><img src="https://github.com/katholt/Kleborate/blob/development/images/ybt_tree_jun2021.png" alt="ybt tree v2" width="70%"></p>


## Aerobactin and salmochelin (primarily mobilised by virulence plasmids)
We further explored the genetic diversity of the aerobactin (_iuc_) and salmochelin (_iro_) loci among a dataset of 2733 _Klebsiella_ genomes (see [this paper](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-018-0587-5)). We identified five _iro_ and six _iuc_ lineages (see figure), each of which was associated with a specific location within _K. pneumoniae_ genomes. Based on this analysis, we developed a MLST-style approach for assigning aerobactin sequence types (AbST) and salmochelin sequence types (SmST) which is implemented in Kleborate.

* The most common lineages are _iuc1_ and _iro1_, which are found together on the FIBk virulence plasmid KpVP-1 (typified by pK2044 or pLVPK common to the hypervirulent clones ST23, ST86, etc). 
* _iuc2_ and _iro2_ lineages were associated with the alternative FIBk virulence plasmid KpVP-2 (typified by Kp52.145 plasmid II from the K2 ST66 lab strain known as Kp52.145 or CIP 52.145 or B5055). 
* _iuc5_ and _iro5_ originate from _E. coli_ and are carried (often together) on _E. coli_ FII plasmids that can transfer to _K. pneumoniae_. 
* The lineages _iuc2A_, _iuc3_ and _iro4_ were associated with other novel FIBk plasmids that had not been previously described in _K. pneumoniae_, but sequences for which are included in [the paper](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-018-0587-5). 
* The salmochelin locus present in ICE<i>Kp1</i> constitutes its own lineage _iro3_, and the aerobactin locus present in the chromosome of ST67 _K. pneumoniae_ subsp _rhinoscleromatis_ strains constitutes its own lineage _iuc4_. 

<p align="center"><img src="https://github.com/katholt/Kleborate/blob/master/images/iuc_iro_trees.png" alt="iuc and iro trees" width="70%"></p>

Please note that the aerobactin _iuc_ and salmochelin _iro_ lineage names were updated between Kleborate version 0.2.0 and 0.3.0 to match the consistent nomenclature used in [the paper](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-018-0587-5). The AbST and SmST allele numbers are unchanged. Lineage name re-assignments are:

| v0.2.0        | v0.3.0+        | location (see [paper](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-018-0587-5) for details)
| ------------- | ------------- |------------------
| *iuc 2*         | *iuc 1*         | KpVP-1 (e.g. pLVPK) |
| *iuc 3B*        | *iuc 2*         | KpVP-2 (e.g. Kp52.145 plasmid II) |
| *iuc 3A*        | *iuc 2A*        | other plasmids |
| *iuc 4*         | *iuc 3*         | other plasmids |
| *iuc 5*         | *iuc 4*         | rhinoscleromatis chromosome |
| *iuc 1*         | *iuc 5*         | _E. coli_ variant |
| *iro 3*         | *iro 1*         | KpVP-1 (e.g. pLVPK) |
| *iro 4*         | *iro 2*         | KpVP-2 |
| *iro 5*         | *iro 3*         | ICE<i>Kp1</i> |
| *iro 2*         | *iro 4*         | _Enterobacter_ variant |
| *iro 1*         | *iro 5*         | _E. coli_ variant |

#### Note on _iucA_ sequence update:
In Kleborate version 2.2.0 and earlier, the majority of _iucA_ alleles had a sequence length of 1791 bp, with the exception being those associated with lineage _iuc 5_ which have a length of 1725 bp. Related to this, _iucA_ in genomes with _iuc 3_ encoded a premature stop codon resulting in a significantly truncated and presumably non-functional IucA protein (i.e. at 2% length of the intact amino acid sequence), despite experimental evidence showing siderophore activity in _iuc 3_+ isolates. In light of this evidence, the sequences of _iucA_ genes with the longer ~1791 bp length were updated to ~1725 bp by removing the first 66 bp. These changes are captured in Kleborate version 2.3.0 onwards, and address the truncation issue in _iuc 3_+ genomes. The following _iucA_ alleles and AbST profiles have also been retired due to sequence redundancy following the update:
* alleles: _iucA_48_, _iucA_49_, _iucA_52_
* profiles: AbST 70, 82, 83

## Hypermucoidy genes

The _rmpA_ and _rmpA2_ genes are associated with the hypermucoidy phenotype that is a virulence feature that is often observed in hypervirulent _K. pneumoniae_ strains. Recent work has revealed that _rmpA_ serves as a transcriptional regulator for the _rmpD_ and _rmpC_ genes, and together these genes comprise the _rmpADC_ (or _rmp_) locus. _rmpC_ is involved in the upregulation of capsule expression while _rmpD_ drives hypermucoviscosity (see this paper on [rmpC](https://mbio.asm.org/content/10/2/e00089-19) and this one on [rmpD](https://mbio.asm.org/content/11/5/e01750-20) for more information.) 

In light of this information, we screened and extracted the _rmpA_, _rmpD_ and _rmpC_ sequences from the 2733 genomes included in the aerobactin and salmochelin study, and generated a RmST typing scheme. We observed four distinct _rmp_ lineages, which were associated with the KpVP-1 (_rmp 1_), KpVP-2 (_rmp 2_), _iuc2A_ virulence plasmids (_rmp 2A_) and ICE<i>Kp1</i> (_rmp 3_). The details of this novel virulence typing scheme have not yet been published. As mentioned above, Kleborate will screen for _rmpADC_ and report a sequence type, along with the associated lineage and mobile genetic element, in addition to screening for _rmpA2_, which is reported in a separate column.

#### Note:
* Alleles for each gene are sourced from the [BIGSdb](http://bigsdb.pasteur.fr/klebsiella/klebsiella.html), while additional _rmpA_ alleles have also been added to Kleborate.
* The _rmpA_ and _rmpA2_ share ~83% nucleotide identity so are easily distinguished.
* Unique (non-overlapping) nucleotide BLAST hits with >95% identity and >50% coverage are reported. Note multiple hits to the same gene are reported if found. E.g. the NTUH-K2044 genome carries _rmpA_ in the virulence plasmid and also in ICE<i>Kp1</i>, which is reported in the _rmpA_ column as `rmpA_11(ICEKp1),rmpA_2(KpVP-1)`.
* As with the other virulence genes, truncations in the _rmpA_ and _rmpA2_ genes are expressed as a percentage of the amino acid length from the start codon, e.g. `rmpA_5-54%` indicates the RmpA protein is truncated after 54% length of the intact amino acid sequence. These truncations appear to be common, due to insertions and deletions within a poly-G tract, and almost certainly result in loss of protein function.
