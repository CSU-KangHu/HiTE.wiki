# Evaluation of HiTE Using BM_RM2 and BM_EDTA
(manuscript Fig. 2; Supplementary Table 2).
1. Download the [Reference Genome](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/433/935/GCF_001433935.1_IRGSP-1.0/GCF_001433935.1_IRGSP-1.0_genomic.fna.gz) of Rice.
2. Unzip and run [HiTE](https://github.com/CSU-KangHu/HiTE#install_singularity) or [nextflow of HiTE](https://github.com/CSU-KangHu/HiTE/wiki/Run-HiTE-with-Nextflow)
```sh
#run HiTE nextflow
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1

#HiTE nextflow automatically allocates computing task resources, using a maximum of 40 threads and 200GB of memory.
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

## Resource Utilization Test
![image](https://user-images.githubusercontent.com/22925278/222890349-6e21be9a-d4ae-4c3f-a279-e202ca456f03.png)

<html>
    <table style="margin-left: auto; margin-right: auto;">
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222895602-cc73538a-9397-4c9c-b6e4-c5773384d82e.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222895633-bef25a1b-7c77-4763-8f7a-866360addbc8.png">
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222896909-3ee07560-3557-4e8a-818a-0c16c99c45fb.png">                
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222895673-c7b479d1-5a14-4acc-928d-299150040384.png">              
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222895732-18eda3f0-04c2-42d8-ab09-90aabee040aa.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/222895756-ae9ea560-f6ca-4048-99df-1303e27a1491.png">
            </td>
        </tr>
    </table>
</html>



