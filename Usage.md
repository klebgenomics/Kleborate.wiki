## Input files

Kleborate takes _Klebsiella_ genome assemblies in FASTA format (can be gzipped). It will work on either draft or completed assemblies, though completed is better because it reduces the risk of fragmented genes/loci.

If you have unassembled reads, you will need to assemble them before running Kleborate. You can try our [Unicycler](https://github.com/rrwick/Unicycler) assembler which works great on Illumina or hybrid Illumina + Nanopore/PacBio reads. Or check out this [guide to bacterial genome assembly](https://github.com/rrwick/Trycycler/wiki/Guide-to-bacterial-genome-assembly).



## Basic usage

__Basic screening for species, MLST and virulence loci:__<br>
```bash
kleborate -o results.txt -a *.fasta
```

__Turn on screening for resistance genes:__<br>
```bash
kleborate --resistance -o results.txt -a *.fasta
```

__Turn on screening for K & O antigen loci:__<br>
```bash
kleborate --kaptive -o results.txt -a *.fasta
```

__Turn on all of Kleborate's optional screens (resistance genes, K and O loci):__<br>
```bash
kleborate --all -o results.txt -a *.fasta
```

__Screen everything in a set of gzipped assemblies:__<br>
```bash
kleborate --all -o results.txt -a *.fasta.gz
```



## Full usage options

```
usage: kleborate -a ASSEMBLIES [ASSEMBLIES ...] [-r] [--kaptive_k]
                 [--kaptive_o] [-k] [--all] [-o OUTFILE]
                 [--kaptive_k_outfile KAPTIVE_K_OUTFILE]
                 [--kaptive_o_outfile KAPTIVE_O_OUTFILE]
                 [--min_identity MIN_IDENTITY] [--min_coverage MIN_COVERAGE]
                 [--min_spurious_identity MIN_SPURIOUS_IDENTITY]
                 [--min_spurious_coverage MIN_SPURIOUS_COVERAGE]
                 [--force_index] [-h] [--version]

Kleborate: a tool for characterising virulence and resistance in Klebsiella

Required arguments:
  -a ASSEMBLIES [ASSEMBLIES ...], --assemblies ASSEMBLIES [ASSEMBLIES ...]
                        FASTA file(s) for assemblies

Screening options:
  -r, --resistance      Turn on resistance genes screening (default: no
                        resistance gene screening)
  --kaptive_k           Turn on Kaptive screening of K loci (default: do not
                        run Kaptive for K loci)
  --kaptive_o           Turn on Kaptive screening of O loci (default: do not
                        run Kaptive for O loci)
  -k, --kaptive         Equivalent to --kaptive_k --kaptive_o
  --all                 Equivalent to --resistance --kaptive

Output options:
  -o OUTFILE, --outfile OUTFILE
                        File for detailed output (default:
                        Kleborate_results.txt)
  --kaptive_k_outfile KAPTIVE_K_OUTFILE
                        File for full Kaptive K locus output (default: do not
                        save Kaptive K locus results to separate file)
  --kaptive_o_outfile KAPTIVE_O_OUTFILE
                        File for full Kaptive O locus output (default: do not
                        save Kaptive O locus results to separate file)

Settings:
  --min_identity MIN_IDENTITY
                        Minimum alignment identity for main results
  --min_coverage MIN_COVERAGE
                        Minimum alignment coverage for main results
  --min_spurious_identity MIN_SPURIOUS_IDENTITY
                        Minimum alignment identity for spurious results
  --min_spurious_coverage MIN_SPURIOUS_COVERAGE
                        Minimum alignment coverage for spurious results

Other:
  --force_index         Rebuild the BLAST index at the start of execution

Help:
  -h, --help            Show this help message and exit
  --version             Show program's version number and exit
```
