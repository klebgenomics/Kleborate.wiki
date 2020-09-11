By using the `--resistance` option, Kleborate will screen for acquired resistance genes and some chromosomal mutations for which there is good evidence of association with drug resistance.

## Acquired AMR genes
Kleborate screens input genomes against a curated version of the [CARD database](https://card.mcmaster.ca/) of acquired resistance gene alleles, and groups these by drug class for reporting purposes. (Note the resistance database was recently updated; up to v1.0.0 we used an alternative database based on ARG-Annot.)

Kleborate attempts to report the best matching allele for each acquired AMR gene detected in the genome:
* Exact nucleotide matches are reported with no further annotation (e.g. "TEM-15"). 
* If no exact nucleotide match is found, Kleborate searches for an exact amino acid match, and will report this with a "^" symbol (e.g. "TEM-15^" indicates an exact match to the TEM-15 protein sequence but with 1 or more nucleotide differences). If no exact amino acid match is found, the closest nucleotide match is reported with "\*" symbol (e.g. "TEM-30\*" indicates no precise nucleotide or amino acid match is found, but the closest nucleotide match is to TEM-30). 
* If the length of a nucleotide match is less than 100% but >90% of the length of the closest reported allele (i.e. a partial match), this is indicated with `?`.
* If the length of a nucleotide match is <80% of the length of the closest reported allele, this is reported in the `spurious_resistance_hits` column. Read more about spurious hits [[here|Assembly-quality#spurious-hits]].
* Kleborate will next translate all detected AMR genes into amino acid sequence, and any truncations (expressed as % amino acid length from the start codon) are reported (e.g. "TEM-15-42%" denotes a TEM-15 sequence where the first 42% of the sequence from the start codon is intact). Note that these truncations can either arise through premature stop codons or if the gene spans a contig break. 
AMR genes with truncations that exceed 10% of the expected amino acid length are reported in the `truncated_resistance_hits` column.
* Note that KpSC carry a core beta-lactamase gene (SHV in _K. pneumoniae_, LEN in _K. variicola_, OKP in _K. quasipneumoniae_) that confers clinically significant resistance to ampicillin. As these are present in all KpSC genomes, non-ESBL alleles of these genes are reported in the 'Bla_chr' column, and not included in the count of acquired resistance genes or drug classes.
* ESBL alleles of SHV are almost always carried on plasmids (in addition to the intrinsic narrow-spectrum SHV/LEN/OKP allele in the chromosome). However it is possible to have a mutation in a chromosomal SHV gene that gives a match to an ESBL allele, which would be reported in the ESBL column and counted as an acquired gene (and it is very hard to tell the difference without manual exploration of the genetic context). See [this paper](http://www.pnas.org/content/112/27/E3574.long) for more information.
* Note that _oqxAB_ and _fosA_ are also core genes in _K. pneumoniae_ and don't confer clinical resistance to fluoroquinolones or fosfomycin, hence Kleborate does not report them.

## SHV mutations associated with ESBL resistance and resistance to inhibitors
There exists large discrepancies in the functional subclass assignment (e.g. narrow-spectrum, ESBL etc.) of beta-lactamases across the various AMR databases. Complicating the functional class assignment for the SHV beta-lactamases is the fact that _Kp_ strains carry an intrinsic SHV gene that confers only narrow spectrum resistance, and can be difficult to distinguish from the mobile ESBL forms of SHV. Recent mathematical modelling of the SHV alleles, followed by experimental validation, has revealed significant amino acid mutations that distinguish ESBL alleles from "wild type" narrow spectrum alleles and those with resistance to beta-lactamase inhibitors (see [this paper](https://aac.asm.org/content/64/7/e02293-19.abstract) for more information). Notably, substitutions at amino acid positions 179 or 238 are essential for ESBLs while those at position 69 are linked to resistance of beta-lactamase inhibitors.

These mutations, along with those at the positions outlined in the table below, are detected and reported in the `SHV_mutations` column. Further, detection of essential mutations (i.e. those marked as class modifying) will guide the placement of novel SHV alleles to the suitable drug class column (e.g. detection of an ESBL-associated mutation at site 238 will place the novel SHV allele in the ESBL column).

| AA site      | Residue in SHV-1   | Known mutations | Class modifying?   |
| -------------| ------------- |------------------| ------------------|
| 238          | G         | S, A |  ESBL |
| 179          | D         | N, A, G | ESBL|
| 169          | L        | R | ESBL |
| 148          | K         | V | ESBL (only with 35Q)|
| 69        | M         | I, L | Bla_inhR |
| 25        | A         | T, S | - |
| 35        | L        | Q | - |
| 156         | G         | D | - |
| 146         | A        | T, V | - |
| 234        | K         | R | - |
| 240        | E         | K, R | - |

## Additional chromosomal mutations associated with AMR
Using the `--resistance` option also turns on screening for chromosomal mutations for which there is strong evidence of an association with clinical resistance in KpSC (note these are ONLY reported if the genome was recognised as part of the KpSC):
* Fluoroquinolone resistance SNPs: GyrA 83 & 87 and ParC 80 & 84. These appear in the `Flq_mutations` column.
* Colistin resistance due to truncation or loss of core genes MgrB or PmrB. If these genes are missing or truncated, this information will be reported in the 'Col_mutations' column (truncations are expressed as % amino acid length from the start codon). Note if MgrB and PmrB are present and not truncated then nothing about them will be reported in the 'Col' column.
* OmpK35 and OmpK36 truncations and point mutations shown to result in reduced susceptibility to beta-lactamases. This information will be reported in the `Omp_mutations` column (truncations are expressed as % amino acid length from the start codon). Note if these core genes are present and not truncated then nothing about them will be reported in the 'Omp' column. The specific effect of OmpK mutations on drug susceptibility depends on multiple factors including what combinations of OmpK35 and OmpK36 alleles are present and what beta-lactamase genes are present (this is why we report them in their own column separate to Bla genes). See e.g. [this paper](https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1007218) and [this one](https://www.nature.com/articles/s41467-019-11756-y) for more information on OmpK genes and drug resistance.

Note these do not count towards acquired resistance gene counts, but do count towards drug classes (with the exception of Omp mutations, whose spectrum of effects depends on the presence of acquired beta-lactamases and thus their impact on specific beta-lactam drug classes is hard to predict).

## Reporting of AMR determinants by drug class
All resistance results (both for the gene screen and mutation screen) are grouped by drug class (according to the [ARG-Annot](https://www.ncbi.nlm.nih.gov/pubmed/24145532) DB), with beta-lactamases broken down into [Lahey](https://www.lahey.org/Studies/) classes (now maintained at [BLDB](http://www.bldb.eu/)), as follows: 
* AGly_acquired (aminoglycosides)
* Bla_acquired (beta-lactamases)
* Bla_inhR (beta-lactamases with resistance to beta-lactamase inhibitors)
* Bla_Carb (carbapenemase)
* Bla_ESBL (extended spectrum beta-lactamases)
* Bla_ESBL_inhR (extended spectrum beta-lactamases with resistance to beta-lactamase inhibitors)
* Fcyn (fosfomycin)
* Flq (fluoroquinolones)
* Gly (glycopeptides)
* MLS (macrolides)
* Phe (phenicols)
* Rif (rifampin)
* Sul (sulfonamides)
* Tet (tetracyclines)
* Tmt (trimethoprim)
* Tgc (tigecycline)

Note there is a separate column `Omp_mutations` reporting known resistance-related mutations in the OmpK35 and OmpK36 osmoporins. See above for details.

Note that Kleborate reports resistance results for all antimicrobial classes with confidently attributable resistance mechanisms in KpSC. Not all of these are actually used clinically for treatment of KpSC infections (e.g. MLS, Rif) but they are still reported as the presence of acquired resistance determinants to these classes is of interest to researchers for other reasons (e.g. these genes can be useful markers of MGEs and MGE spread; there is potential for use of these drugs against other organisms to select for KpSC in co-infected patients or in the environment). For an overview of antimicrobial resistance and consensus definitions of multidrug resistance (MDR), extensive drug resistance (XDR) and pan drug resistance in Enterobacteriaceae, see [Magiorakos 2012](https://www.clinicalmicrobiologyandinfection.com/article/S1198-743X(14)61632-3/fulltext).
