If you don't have good quality assemblies (e.g. if QC metrics from Kleborate indicate problems), then MLST assignment for the chromosomal and virulence locus schemes can also be achieved direct from KpSC reads using [SRST2](https://github.com/katholt/srst2):

* Download the MLST, YbST, CbST, AbST, SmST, RmST allele sequences and profile tables from the [data directory](https://github.com/katholt/Kleborate/tree/master/kleborate/data) in this repository.
* Install [SRST2](https://github.com/katholt/srst2) if you don't already have it (`git clone https://github.com/katholt/srst2`).
* Run SRST2, setting the `--mlst_scheme` and `--mlst_definitions` to point to the relevant ST, allele sequences and profile tables.

Note that currently you can only run SRST2 with one MLST scheme at a time, so in order to type multiple schemes e.g. MLST + YbST + CbST you will need to run multiple separate commands e.g.
```
srst2 --input_pe reads_1.fastq.gz reads_2.fastq.gz --output YbST --log --mlst_db ybt_alleles.fasta --mlst_definitions YbST_profiles.txt
srst2 --input_pe reads_1.fastq.gz reads_2.fastq.gz --output CbST --log --mlst_db clb_alleles.fasta --mlst_definitions CbST_profiles.txt
srst2 --input_pe reads_1.fastq.gz reads_2.fastq.gz --output Klebs --log --mlst_db Klebsiella_pneumoniae.fasta --mlst_definitions kpneumoniae.txt
```