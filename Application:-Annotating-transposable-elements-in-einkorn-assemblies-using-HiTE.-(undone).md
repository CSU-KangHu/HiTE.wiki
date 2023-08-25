# Annotation of Wild and Domesticated Einkorn Transposable Elements (TEs)
On August 2nd, 2023, Ahmed et al. published an article in the journal **Nature**, presenting chromosome-scale reference assemblies of one wild and one domesticated einkorn accession. Citation: Ahmed, H.I., Heuberger, M., Schoen, A. et al. Einkorn genomics sheds light on history of the oldest domesticated wheat. Nature 620, 830–838 (2023). https://doi.org/10.1038/s41586-023-06389-7

## Genome Data Download
The genome data for one Wild einkorn accession, TA299 (T. monococcum L. subsp. aegilopoides; race α), and one domesticated einkorn accession, TA10622 (T. monococcum L. subsp. monococcum), can be downloaded from the following link:
https://datadryad.org/stash/dataset/doi:10.5061/dryad.v41ns1rxj

## Annotation Using HiTE
### HiTE Run Script (TA299)
```sh
#!/bin/bash
genome=/public/home/hpc194701009/KmerRepFinder_test/genome/TA299_v1.1.fasta
outdir=/public/home/hpc194701009/KmerRepFinder_test/library/HiTE_lib/TA299
/usr/bin/time -v /public/software/singularity/bin/singularity run -B /public/home/hpc194701009:/public/home/hpc194701009 \
  --pwd /HiTE \
  /public/home/hpc194701009/HiTE.sif python main.py \
  --genome $genome \
  --thread 40 \
  --outdir $outdir \
  --plant 1 \
  --annotate 1
```
### HiTE Runtime (TA299)
* User time (seconds): 9193769.64
* System time (seconds): 491451.97
* Percent of CPU this job got: 2133%
* Elapsed (wall clock) time (h:mm:ss or m:ss): 126:07:10
* Maximum resident set size (kbytes): 45656344

### TE Content in the Genome
![image](https://github.com/CSU-KangHu/HiTE/assets/22925278/28cb0b48-a87b-4bae-91c5-4b894e6ae0eb)

### HiTE Results Download:
The HiTE annotation results for TA299 and TA10622 can be downloaded from [Google Drive](https://drive.google.com/file/d/1vQLamfINdJ5iDwggYigWKe7Gor4t6JMK/view?usp=sharing). Each directory contains three annotation results:
1. TE consensus library.
2. TE annotation files.
3. Information of LTR on genome.