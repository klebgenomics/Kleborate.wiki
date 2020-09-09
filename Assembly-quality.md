The quality and completeness of Kleborate results depends on the quality of the input genome assemblies. In general, you can expect good results from draft genomes assembled with tools like SPAdes from high-depth (>50x) Illumina data, however it is always possible that key genes subject to genotyping may be split across contigs which can create problems for detecting and typing them accurately.

#### Assembly quality metrics
We provide some basic assembly statistics (contig count, N50, largest contig size, detection of ambiguous bases) to help users understand their Kleborate results in the context of assembly quality, but we recommend users conduct more comprehensive QC themselves before running Kleborate (e.g. screen for contamination, etc).

The column QC_warnings will be populated with flags to indicate if assembly metrics fail any of the following criteria:
* total_size: total assembly size <5.0 Mbp or >6.5 Mbp
* N50: N50  <10 kbp
* ambiguous_bases: any bases other than A, C, G, T present in assembly

#### Spurious hits
The default criteria for detection of virulence and resistance genes targeted for genotyping in Kleborate are minimum nucleotide identity ≥90% and minimum nucleotide sequence coverage ≥80% (these parameters can be changed in the run command).

To alert users to the possibility that target genes may be missed because of contig breaks or other assembly quality issues, Kleborate will also report the presence of 'spurious' BLAST hits that pass more relaxed criteria (default ≥80% identity, ≥40% coverage), in the dedicated columns `spurious_virulence_hits` and `spurious_resistance_hits`.

Note this is different to truncation detection, which is based on the proportion of translated protein sequence that is present within high quality nucleotide sequence hits (default ≥90% identity and ≥80% coverage).

E.g. if there is a full-length nucleotide hit to gene X, but the translated protein sequence has a stop codon after the first 60% of amino acids, this will be reported as a high quality match in the relevant genotyping column (e.g. a drug class or virulence allele column) but flagged there as truncated (`geneX-60%`). However if gene X is broken in the assembly, with 65% of the nucleotide sequence detected in one contig and the other 35% detected in another contig, this will be reported in the relevant spurious hits column (`spurious_virulence_hits` or `spurious_resistance_hits`) as `geneX?-65%`.