The quality and completeness of Kleborate results depends on the quality of the input genome assemblies. 

We provide some basic assembly statistics (contig count, N50, largest contig size, detection of ambiguous bases) to help users understand their Kleborate results in the context of assembly quality, but we recommend users conduct more comprehensive QC themselves before running Kleborate (e.g. screen for contamination, etc).

The column QC_warnings will be populated with flags to indicate if assembly metrics fail any of the following criteria:
* total_size: total assembly size <5.0 Mbp or >6.5 Mbp
* N50: N50  <10 kbp
* ambiguous_bases: any bases other than A, C, G, T present in assembly