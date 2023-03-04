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
![pipeline-dag-2023-03-04-20-21-32](https://user-images.githubusercontent.com/22925278/222903600-53a2d50d-4bfb-4791-bcc9-907dee3e8284.png)

* **EnvCheck**: Checks the software dependencies required.
* **LTR**: Detects LTR transposons based on the input genome.
* **splitGenome**: Divides the genome into chunks; each chunk has no data dependence and can be distributed to multiple nodes for parallel computing.
* **coarseBoundary**: Performs pairwise alignment on the chunk genome and determines the coarse-grained boundaries of transposable elements (TEs).
* **TIR**: Identifies TIR transposons with fine-grained boundaries determined from the coarse-grained boundaries of TEs.
* **Helitron**: Identifies Helitron transposons with fine-grained boundaries determined from the coarse-grained boundaries of TEs.
* **OtherTE**: Identifies non-LTR transposons based on the coarse-grained boundaries of TEs using homology searches.
* **UnwrapNested**: Unwraps nested TEs.
* **BuildLib**: Builds and classifies TE instances using cd-hit and RepeatClassifier.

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



