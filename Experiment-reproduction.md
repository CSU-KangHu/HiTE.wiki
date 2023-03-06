# Evaluation of HiTE Using BM_RM2 and BM_EDTA

We have developed HiTE nextflow, which is very convenient for reproducing experimental results. If you do not know how to run HiTE nextflow, please refer to the [HiTE nextflow tutorial](https://github.com/CSU-KangHu/HiTE/wiki/Run-HiTE-with-Nextflow).

The following is an example of reproducing the benchmarking of rice. You can reproduce the benchmarkings of other species in the same way.

## BM_RM2 reproduction
* Prerequisites:
  1. Download the [Reference Genome](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/433/935/GCF_001433935.1_IRGSP-1.0/GCF_001433935.1_IRGSP-1.0_genomic.fna.gz) of Rice.
  2. Unzip the genome file and run [nextflow of HiTE](https://github.com/CSU-KangHu/HiTE/wiki/Run-HiTE-with-Nextflow)
```sh
# run HiTE nextflow [support singularity, docker, and conda]
# HiTE nextflow automatically allocates computing task resources, using a maximum of 40 threads and 200GB of memory.
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1 \
--BM_RM2 \
--species rice #[dmel, rice, cb, zebrafish]

# e.g., nextflow run HiTE -profile singularity \
#--genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
#--outdir /homeb/hukang/KmerRepFinder_test/library/nextflow_test/rice/ \
#--plant 1 \
#--BM_RM2 \
#--species rice

# If you have already run HiTE and generated confident_TE.cons.fa in the --outdir directory, you can choose to skip the HiTE step.
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1 \
--BM_RM2 \
--species rice \
--skip_HiTE

# 检查res.log文件，你会发现如下输出：
```

## BM_EDTA reproduction
* Prerequisites:
  1. Install [EDTA with conda](https://github.com/oushujun/EDTA)
```sh
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1 \
--BM_EDTA \
--EDTA_home ${EDTA_home} \
--species rice \
--skip_HiTE

# e.g., nextflow run HiTE -profile singularity \
#--genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
#--outdir /homeb/hukang/KmerRepFinder_test/library/nextflow_test/rice/ \
#--plant 1 \
#--BM_EDTA \
#--EDTA_home /home/hukang/EDTA \
#--species rice \
#--skip_HiTE

```


3. 退出nextflow环境，激活HiTE环境
```sh
conda deactivate
conda activate HiTE
```
4. 进行BM_RM2测试
```sh
cd ${output_dir} && RepeatMasker -lib ${pathTo/curatedLib}/oryrep.ref -nolow -pa 40 ${output_dir}/confident_TE.cons.fa
mkdir rm2_test
cd rm2_test && rm -rf * && sh ${pathTo/RM2_test_script}/get_family_summary_paper.sh ${output_dir}/confident_TE.cons.fa.out >> ${output_dir}/res.log

```
5. 进行BM_EDTA测试
```sh
cd ${output_dir} && RepeatMasker -e ncbi -pa 40 -q -no_is -norna -nolow -div 40 -lib ${pathTo/curatedLib}/oryrep.ref -cutoff 225 ${EDTA_home}/krf_test/rice_v7/all.chrs.con && mv ${EDTA_home}/krf_test/rice_v7/all.chrs.con.out ${ref_dir}/rice_v7/repbase.out

#cd ${out_dir}/rice_v7/HiTE && RepeatMasker -e ncbi -pa 40 -q -no_is -norna -nolow -div 40 -lib ${out_dir}/rice_v7/HiTE/confident_TE.cons.fa.classified -cutoff 225 ${EDTA_home}/krf_test/rice_v7/all.chrs.con && mv ${EDTA_home}/krf_test/rice_v7/all.chrs.con.out ${out_dir}/rice_v7/HiTE/HiTE.out
#cd ${out_dir}/rice_v7/HiTE && perl ${EDTA_home}/lib-test.pl -genome ${EDTA_home}/krf_test/rice_v7/all.chrs.con -std ${ref_dir}/rice_v7/repbase.out -tst ${out_dir}/rice_v7/HiTE/HiTE.out -cat Total

```



# HiTE Nextflow Test Report
## Pipeline of HiTE nextflow
![image](https://user-images.githubusercontent.com/22925278/222969417-0c1ba4a1-1bb5-4724-965d-0a2b0e0f9a30.png)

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
![1678069543235](https://user-images.githubusercontent.com/22925278/223005360-4cd4636a-6e20-4b77-81d5-79a26f7d5ce4.jpg)


<html>
    <table style="margin-left: auto; margin-right: auto;">
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005482-060c64ce-2bf6-4636-9c77-57003694bdb3.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005532-f7271ecb-55b3-4e3f-8355-6d9754ebc1c6.png">
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005668-61ff47f8-20d5-46b9-9089-67fe68d062ae.png">    
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005737-b42f6c29-cf73-4731-8baf-eda3cac8a8de.png">   
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005801-548544ca-c1a7-418c-aa73-8f440c4908e8.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223005842-c5ee5f2e-9064-4565-85d4-dc98b7b220ee.png">
            </td>
        </tr>
    </table>
</html>



