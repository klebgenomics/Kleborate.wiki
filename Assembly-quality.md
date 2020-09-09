The quality and completeness of Kleborate results depends on the quality of the input genome assemblies. In general, you can expect good results from draft genomes assembled with tools like SPAdes from high-depth (>50x) Illumina data, however it is always possible that key genes subject to genotyping may be split across contigs which can create problems for detecting and typing them accurately.


#### Assembly quality metrics

We provide some basic assembly statistics to help users understand their Kleborate results in the context of assembly quality, but we recommend users conduct more comprehensive QC themselves before running Kleborate (e.g. screen for contamination, etc).

The following assembly quality metrics are reported by Kleborate:
* contig count
* N50 (bp)
* largest contig size (bp)
* total size (bp)
* detection of ambiguous bases (yes or no). If yes, the number of ambiguous bases is also provided in brackets.

Additionally, the following warnings that may be indicative of a poorly assembled and/or contaminated assembly are printed in the `QC_warnings` column:
* `ambiguous_bases`: the detection of ambiguous bases
* `total_size`: if the total length of the assembly falls under 4.5 Mbp or exceeds 7.5 Mbp (based on the distribution of assembly sizes observed for <i>K. pneumoniae</i> assemblies. 
* `N50`: N50 < 10000bp


#### Spurious hits
The default criteria for detection of virulence and resistance genes targeted for genotyping in Kleborate are minimum nucleotide identity ≥90% and minimum nucleotide sequence coverage ≥80% (these parameters can be changed in the run command).

To alert users to the possibility that target genes may be missed because of contig breaks or other assembly quality issues, Kleborate will also report the presence of 'spurious' BLAST hits that pass more relaxed criteria (default ≥80% identity, ≥40% coverage), in the dedicated columns `spurious_virulence_hits` and `spurious_resistance_hits`.

Note this is different to truncation detection, which is based on the proportion of translated protein sequence that is present within high quality nucleotide sequence hits (default ≥90% identity and ≥80% coverage).

E.g. if there is a full-length nucleotide hit to gene X, but the translated protein sequence has a stop codon after the first 60% of amino acids, this will be reported as a high quality match in the relevant genotyping column (e.g. a drug class or virulence allele column) but flagged there as truncated (`geneX-60%`). However if gene X is broken in the assembly, with 65% of the nucleotide sequence detected in one contig and the other 35% detected in another contig, this will be reported in the relevant spurious hits column (`spurious_virulence_hits` or `spurious_resistance_hits`) as `geneX?-65%`.