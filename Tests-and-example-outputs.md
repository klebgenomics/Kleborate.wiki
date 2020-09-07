## Example output

### Test commands

Run these commands to test out Kleborate using some of the test data provided in the `/test` directory of this repository:

```bash
# 1) basic genotyping (no resistance typing, K serotype prediction using wzi allele only)
kleborate -o results.txt -a Kleborate/test/test_genomes/GCF_002248955.1.fna.gz Kleborate/test/test_genomes/GCF_003095495.1.fna.gz Kleborate/test/test_genomes/GCF_000009885.1.fna.gz Kleborate/test/test_genomes/GCF_900501255.1.fna.gz Kleborate/test/test_genomes/GCF_000019565.1.fna.gz Kleborate/test/test_genomes/GCF_000492415.1.fna.gz Kleborate/test/test_genomes/GCF_000492795.1.fna.gz

# 2) with resistance typing (K serotype prediction using wzi allele only)
kleborate -o results_res.txt --resistance -a Kleborate/test/test_genomes/GCF_002248955.1.fna.gz Kleborate/test/test_genomes/GCF_003095495.1.fna.gz Kleborate/test/test_genomes/GCF_000009885.1.fna.gz Kleborate/test/test_genomes/GCF_900501255.1.fna.gz Kleborate/test/test_genomes/GCF_000019565.1.fna.gz Kleborate/test/test_genomes/GCF_000492415.1.fna.gz Kleborate/test/test_genomes/GCF_000492795.1.fna.gz

# 3) with resistance typing & full K/O serotype prediction using Kaptive (slower)
kleborate -o results_res_kaptive.txt --all -a Kleborate/test/test_genomes/GCF_002248955.1.fna.gz Kleborate/test/test_genomes/GCF_003095495.1.fna.gz Kleborate/test/test_genomes/GCF_000009885.1.fna.gz Kleborate/test/test_genomes/GCF_900501255.1.fna.gz Kleborate/test/test_genomes/GCF_000019565.1.fna.gz Kleborate/test/test_genomes/GCF_000492415.1.fna.gz Kleborate/test/test_genomes/GCF_000492795.1.fna.gz
```


### Concise results (stdout)

These are the concise Kleborate results that are printed to the terminal, for example 1:

strain | species | ST | virulence_score | Yersiniabactin | YbST | Colibactin | CbST | Aerobactin | AbST | Salmochelin | SmST | RmpADC | RmST | rmpA2 | wzi | K_locus
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
GCF_002248955.1 | Klebsiella pneumoniae | ST15 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi29 | KL106
GCF_003095495.1 | Klebsiella pneumoniae | ST258 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi154 | KL107
GCF_000009885.1 | Klebsiella pneumoniae | ST23 | 4 | ybt 2; ICEKp1 | 326 | - | 0 | iuc 1 | 1 | iro 1,iro 3 | 19,18 | rmp 3; ICEKp1,rmp 1; KpVP-1 | 30-1LV,26 | rmpA2_3-47% | wzi1 | KL1
GCF_900501255.1 | Klebsiella pneumoniae | ST86 | 3 | - | 0 | - | 0 | iuc 1 | 1 | iro 1 | 1 | rmp 1; KpVP-1 | 26 | rmpA2_9*-50% | wzi2 | KL2 (KL30)
GCF_000019565.1 | Klebsiella variicola subsp. variicola | ST146 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi159 | KL30
GCF_000492415.1 | Klebsiella quasipneumoniae subsp. quasipneumoniae | ST1437 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi185 | KL46
GCF_000492795.1 | Klebsiella quasipneumoniae subsp. similipneumoniae | ST1435 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi183 | KL21

For example 2 (ie with resistance typing turned on):

strain | species | ST | virulence_score | resistance_score | Yersiniabactin | YbST | Colibactin | CbST | Aerobactin | AbST | Salmochelin | SmST | RmpADC | RmST | rmpA2 | wzi | K_locus | AGly_acquired | Col_acquired | Fcyn_acquired | Flq_acquired | Gly_acquired | MLS_acquired | Phe_acquired | Rif_acquired | Sul_acquired | Tet_acquired | Tgc_acquired | Tmt_acquired | Bla_acquired | Bla_inhR_acquired | Bla_ESBL_acquired | Bla_ESBL_inhR_acquired | Bla_Carb_acquired | Bla_chr | SHV_mutations | Omp_mutations | Col_mutations | Flq_mutations | truncated_resistance_hits | spurious_resistance_hits
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
GCF_002248955.1 | Klebsiella pneumoniae | ST15 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi29 | KL106 | aac(3)-IId^ | mcr-3.1* | - | - | - | - | catA1^ | - | - | tet(A).v1 | - | - | - | - | - | - | - | SHV-28.v1^ | - | - | - | GyrA-83F;GyrA-87A;ParC-80I | - | -
GCF_003095495.1 | Klebsiella pneumoniae | ST258 | 0 | 3 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi154 | KL107 | aac(3)-IId^;aadA2^;aph3-Ia.v1^;rmtB;sat-2;strA.v1^;strB.v1 | - | - | - | - | erm(42)*;mphA | catA1^ | - | sul1;sul2 | tet(G).v1 | - | - | TEM-1D.v1^ | - | CTX-M-14 | - | KPC-2 | SHV-11.v1 | 35Q | OmpK35-25%;OmpK36GD | MgrB-62%;PmrB-36% | GyrA-83I;ParC-80I | dfrA12?-0% | floR.v2*?
GCF_000009885.1 | Klebsiella pneumoniae | ST23 | 4 | 0 | ybt 2; ICEKp1 | 326 | - | 0 | iuc 1 | 1 | iro 1,iro 3 | 19,18 | rmp 3; ICEKp1,rmp 1; KpVP-1 | 30-1LV,26 | rmpA2_3-47% | wzi1 | KL1 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-11.v1^ | 35Q | - | - | - | - | -
GCF_900501255.1 | Klebsiella pneumoniae | ST86 | 3 | 0 | - | 0 | - | 0 | iuc 1 | 1 | iro 1 | 1 | rmp 1; KpVP-1 | 26 | rmpA2_9*-50% | wzi2 | KL2 (KL30) | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-1^ | - | - | - | - | - | -
GCF_000019565.1 | Klebsiella variicola subsp. variicola | ST146 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi159 | KL30 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | LEN-22*;LEN-22* | - | - | - | - | - | -
GCF_000492415.1 | Klebsiella quasipneumoniae subsp. quasipneumoniae | ST1437 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi185 | KL46 | aac(6')-Ib'.v1;strA.v1*;strB.v1* | - | - | - | - | - | catII.2* | - | sul2 | - | - | dfrA14.v1^ | - | - | - | - | - | OKP-A-3* | - | - | - | - | - | -
GCF_000492795.1 | Klebsiella quasipneumoniae subsp. similipneumoniae | ST1435 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi183 | KL21 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | OKP-B-7* | - | - | - | - | - | -

For example 3 (ie with resistance typing & Kaptive serotyping turned on):

strain | species | ST | virulence_score | resistance_score | Yersiniabactin | YbST | Colibactin | CbST | Aerobactin | AbST | Salmochelin | SmST | RmpADC | RmST | rmpA2 | wzi | K_locus | K_locus_confidence | O_locus | O_locus_confidence | AGly_acquired | Col_acquired | Fcyn_acquired | Flq_acquired | Gly_acquired | MLS_acquired | Phe_acquired | Rif_acquired | Sul_acquired | Tet_acquired | Tgc_acquired | Tmt_acquired | Bla_acquired | Bla_inhR_acquired | Bla_ESBL_acquired | Bla_ESBL_inhR_acquired | Bla_Carb_acquired | Bla_chr | SHV_mutations | Omp_mutations | Col_mutations | Flq_mutations | truncated_resistance_hits | spurious_resistance_hits
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
GCF_002248955.1 | Klebsiella pneumoniae | ST15 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi29 | KL107 | None | O1/O2v2 | Very high | aac(3)-IId^ | mcr-3.1* | - | - | - | - | catA1^ | - | - | tet(A).v1 | - | - | - | - | - | - | - | SHV-28.v1^ | - | - | - | GyrA-83F;GyrA-87A;ParC-80I | - | -
GCF_003095495.1 | Klebsiella pneumoniae | ST258 | 0 | 3 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi154 | KL107 | Good | O2v2 | Good | aac(3)-IId^;aadA2^;aph3-Ia.v1^;rmtB;sat-2;strA.v1^;strB.v1 | - | - | - | - | erm(42)*;mphA | catA1^ | - | sul1;sul2 | tet(G).v1 | - | - | TEM-1D.v1^ | - | CTX-M-14 | - | KPC-2 | SHV-11.v1 | 35Q | OmpK35-25%;OmpK36GD | MgrB-62%;PmrB-36% | GyrA-83I;ParC-80I | dfrA12?-0% | floR.v2*?
GCF_000009885.1 | Klebsiella pneumoniae | ST23 | 4 | 0 | ybt 2; ICEKp1 | 326 | - | 0 | iuc 1 | 1 | iro 1,iro 3 | 19,18 | rmp 3; ICEKp1,rmp 1; KpVP-1 | 30-1LV,26 | rmpA2_3-47% | wzi1 | KL1 | Perfect | O1v2 | Very high | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-11.v1^ | 35Q | - | - | - | - | -
GCF_900501255.1 | Klebsiella pneumoniae | ST86 | 3 | 0 | - | 0 | - | 0 | iuc 1 | 1 | iro 1 | 1 | rmp 1; KpVP-1 | 26 | rmpA2_9*-50% | wzi2 | KL2 | Very high | O1v1 | Very high | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-1^ | - | - | - | - | - | -
GCF_000019565.1 | Klebsiella variicola subsp. variicola | ST146 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi159 | KL30 | Very high | O3/O3a | Very high | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | LEN-22*;LEN-22* | - | - | - | - | - | -
GCF_000492415.1 | Klebsiella quasipneumoniae subsp. quasipneumoniae | ST1437 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi185 | KL46 | Low | O3/O3a | Very high | aac(6')-Ib'.v1;strA.v1*;strB.v1* | - | - | - | - | - | catII.2* | - | sul2 | - | - | dfrA14.v1^ | - | - | - | - | - | OKP-A-3* | - | - | - | - | - | -
GCF_000492795.1 | Klebsiella quasipneumoniae subsp. similipneumoniae | ST1435 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi183 | KL21 | Very high | O12 | Very high | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | OKP-B-7* | - | - | - | - | - | -


### Full results (file)

Here are the full Kleborate results (including assembly quality metrics, and allele calls for all genes in the five MLST schemes) for example 3, written to `results_res_kaptive.txt`:

strain | species | species_match | contig_count | N50 | largest_contig | total_size | ambiguous_bases | QC_warnings | ST | virulence_score | resistance_score | num_resistance_classes | num_resistance_genes | Yersiniabactin | YbST | Colibactin | CbST | Aerobactin | AbST | Salmochelin | SmST | RmpADC | RmST | rmpA2 | wzi | K_locus | K_locus_problems | K_locus_confidence | K_locus_identity | K_locus_missing_genes | O_locus | O_locus_problems | O_locus_confidence | O_locus_identity | O_locus_missing_genes | AGly_acquired | Col_acquired | Fcyn_acquired | Flq_acquired | Gly_acquired | MLS_acquired | Phe_acquired | Rif_acquired | Sul_acquired | Tet_acquired | Tgc_acquired | Tmt_acquired | Bla_acquired | Bla_inhR_acquired | Bla_ESBL_acquired | Bla_ESBL_inhR_acquired | Bla_Carb_acquired | Bla_chr | SHV_mutations | Omp_mutations | Col_mutations | Flq_mutations | truncated_resistance_hits | spurious_resistance_hits | Chr_ST | gapA | infB | mdh | pgi | phoE | rpoB | tonB | ybtS | ybtX | ybtQ | ybtP | ybtA | irp2 | irp1 | ybtU | ybtT | ybtE | fyuA | clbA | clbB | clbC | clbD | clbE | clbF | clbG | clbH | clbI | clbL | clbM | clbN | clbO | clbP | clbQ | iucA | iucB | iucC | iucD | iutA | iroB | iroC | iroD | iroN | rmpA | rmpD | rmpC | spurious_virulence_hits
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
GCF_002248955.1 | Klebsiella pneumoniae | strong | 73 | 194261 | 362142 | 5388659 | no | - | ST15 | 0 | 0 | 5 | 4 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi29 | KL107 | ?-+ | None | 87.89% | KL107_05_wzb,KL107_06_wzc,KL107_07_wbaP,KL107_08,KL107_09,KL107_10,KL107_12,KL107_13,KL107_14,KL107_15 | O1/O2v2 | none | Very high | 98.52% |  | aac(3)-IId^ | mcr-3.1* | - | - | - | - | catA1^ | - | - | tet(A).v1 | - | - | - | - | - | - | - | SHV-28.v1^ | - | - | - | GyrA-83F;GyrA-87A;ParC-80I | - | - | ST15 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
GCF_003095495.1 | Klebsiella pneumoniae | strong | 676 | 16918 | 71716 | 5800539 | no | - | ST258 | 0 | 3 | 10 | 16 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi154 | KL107 | ? | Good | 99.94% |  | O2v2 | ? | Good | 98.38% |  | aac(3)-IId^;aadA2^;aph3-Ia.v1^;rmtB;sat-2;strA.v1^;strB.v1 | - | - | - | - | erm(42)*;mphA | catA1^ | - | sul1;sul2 | tet(G).v1 | - | - | TEM-1D.v1^ | - | CTX-M-14 | - | KPC-2 | SHV-11.v1 | 35Q | OmpK35-25%;OmpK36GD | MgrB-62%;PmrB-36% | GyrA-83I;ParC-80I | dfrA12?-0% | floR.v2*? | ST258 | 3 | 3 | 1 | 1 | 1 | 1 | 79 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
GCF_000009885.1 | Klebsiella pneumoniae | strong | 2 | 5248520 | 5248520 | 5472672 | no | - | ST23 | 4 | 0 | 0 | 0 | ybt 2; ICEKp1 | 326 | - | 0 | iuc 1 | 1 | iro 1,iro 3 | 19,18 | rmp 3; ICEKp1,rmp 1; KpVP-1 | 30-1LV,26 | rmpA2_3-47% | wzi1 | KL1 | none | Perfect | 100.00% |  | O1v2 | none | Very high | 99.13% |  | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-11.v1^ | 35Q | - | - | - | - | - | ST23 | 2 | 1 | 1 | 1 | 9 | 4 | 12 | 9 | 7 | 9 | 6 | 5 | 1 | 1 | 6 | 7 | 7 | 6 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 1 | 1 | 1 | 1 | 1 | 1,21 | 2,39 | 1,19 | 1,5 | 11,2 | 38-86%,2 | 6,2 | -
GCF_900501255.1 | Klebsiella pneumoniae | strong | 134 | 303226 | 623663 | 5449387 | no | - | ST86 | 3 | 0 | 0 | 0 | - | 0 | - | 0 | iuc 1 | 1 | iro 1 | 1 | rmp 1; KpVP-1 | 26 | rmpA2_9*-50% | wzi2 | KL2 | none | Very high | 99.94% |  | O1v1 | none | Very high | 98.46% |  | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | SHV-1^ | - | - | - | - | - | - | ST86 | 9 | 4 | 2 | 1 | 1 | 1 | 27 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | -
GCF_000019565.1 | Klebsiella variicola subsp. variicola | strong | 3 | 5641239 | 5641239 | 5920257 | no | - | ST146 | 0 | 0 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi159 | KL30 | * | Very high | 95.40% |  | O3/O3a | none | Very high | 98.72% |  | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | LEN-22*;LEN-22* | - | - | - | - | - | - | ST146 | 16 | 24 | 30 | 27 | 36 | 22 | 55 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
GCF_000492415.1 | Klebsiella quasipneumoniae subsp. quasipneumoniae | strong | 10 | 5263297 | 5263297 | 5539132 | yes (21956) | ambiguous_bases | ST1437 | 0 | 0 | 4 | 6 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi185 | KL46 | ?+* | Low | 98.02% |  | O3/O3a | none | Very high | 95.96% |  | aac(6')-Ib'.v1;strA.v1*;strB.v1* | - | - | - | - | - | catII.2* | - | sul2 | - | - | dfrA14.v1^ | - | - | - | - | - | OKP-A-3* | - | - | - | - | - | - | ST1437 | 17 | 19 | 69 | 39 | 185 | 21 | 238 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
GCF_000492795.1 | Klebsiella quasipneumoniae subsp. similipneumoniae | strong | 2 | 5142035 | 5142035 | 5241816 | yes (1275) | ambiguous_bases | ST1435 | 0 | 0 | 0 | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | 0 | - | wzi183 | KL21 | * | Very high | 96.81% |  | O12 | none | Very high | 99.01% |  | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | OKP-B-7* | - | - | - | - | - | - | ST1435 | 18 | 88 | 128 | 116 | 11 | 99 | 237 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -



## Code testing

Unit tests are available in the `/test` directory of this repository.


## Visualising outputs in microreact

A helper script to assist users in formatting their Kleborate results for viewing in Microreact is provided in the `/scripts` directory of this repository
