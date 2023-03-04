# Evaluation of HiTE Using BM_RM2 and BM_EDTA
(manuscript Fig. 2; Supplementary Table 2).
1. 下载水稻的[参考基因组](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/433/935/GCF_001433935.1_IRGSP-1.0/GCF_001433935.1_IRGSP-1.0_genomic.fna.gz)
2. 解压并运行[HiTE](https://github.com/CSU-KangHu/HiTE#install_singularity) or [nextflow of HiTE](https://github.com/CSU-KangHu/HiTE/wiki/Run-HiTE-with-Nextflow)
```sh
#run HiTE nextflow
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1

#HiTE nextflow自动分配计算任务资源，最大使用40个线程，200GB内存。
```

# HiTE Nextflow Test Report
## Pipeline of HiTE nextflow
![image](https://user-images.githubusercontent.com/22925278/222871250-44166dda-6982-480f-ac05-adf2f6133795.png)
1. **EnvCheck**: Check the software dependencies required.
2. **LTR**: Detect LTR transposons based on the input genome.
3. **splitGenome**: Divide the genome into chunks; each chunk has no data dependence and can be distributed to multiple nodes for parallel computing.
4. **coarseBoundary**: Perform pairwise alignment on the chunk genome and determine the coarse-grained boundaries of TEs.
5. **TIR**: TIR transposons with fine-grained boundaries determined from the coarse-grained boundaries of TEs.
6. **Helitron**: Helitron transposons with fine-grained boundaries determined from the coarse-grained boundaries of TEs.
7. **OtherTE**: Non-LTR transposons were identified based on the coarse-grained boundaries of TEs using homology searches.
8. **UnwrapNested**: Unwrap nested TEs.
9. **BuildLib**: Build and classify TE instances Using cd-hit and RepeatClassifier.

## 
