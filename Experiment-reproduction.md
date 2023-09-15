# Evaluation of HiTE Using BM_RM2 and BM_EDTA

Due to the fact that Repbase is a paid database, you have to download the Repbase data from [https://www.girinst.org/repbase/](https://www.girinst.org/repbase/) before reproducing our experiments. The latest version available is RepBase28.06.fasta.tar.

After downloading the data, copy the files **athrep.ref, cbrrep.ref, drorep.ref, maize.ref, oryrep.ref, and zebrep.ref** to the HiTE/library directory. For instance, you should include **HiTE/library/oryrep.ref** to reproduce the experiments related to rice.

The following is an example of reproducing the benchmarking of rice. You can reproduce the benchmarkings of other species in the same way.

## BM_RM2 evaluation 
* Prerequisites:
  1. Download Singularity image of HiTE: `singularity pull HiTE.sif docker://kanghu/hite:2.0.4`
  2. Download the [Reference Genome](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/433/935/GCF_001433935.1_IRGSP-1.0/GCF_001433935.1_IRGSP-1.0_genomic.fna.gz) of Rice.
  3. Unzip the genome file.

```sh
# run HiTE.
singularity run -B ${host_path}:${container_path} --pwd /HiTE HiTE.sif python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 \
 --BM_RM2 1 \
 --species rice #[dmel, rice, cb, zebrafish, maize, ath], set --plant 0 if you choose the non-plant species
 
 #e.g., my command: singularity run -B /home/hukang:/home/hukang --pwd /HiTE HiTE.sif python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1 \
 # --BM_RM2 1 \
 # --species rice

# If you have already run HiTE and generated "confident_TE.cons.fa.classified" in the --outdir directory, you can choose to skip the HiTE step to save time.
singularity run -B ${host_path}:${container_path} --pwd /HiTE HiTE.sif python main.py \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1 \
--BM_RM2 1 \
--species rice \
--skip_HiTE 1

# Check the "${output_dir}/BM_RM2.log" file, you will find the following output:
perfect 1:1 match:
1007 perfect.families
number of good families:
91 good.families
total present families:
1469 present.all.families
```

## BM_EDTA evaluation
* Prerequisites:
  1. Download EDTA: `git clone https://github.com/oushujun/EDTA.git`
```sh
singularity run -B ${host_path}:${container_path} --pwd /HiTE HiTE.sif python main.py \
--genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
--outdir ${output_dir} \
--plant 1 \
--BM_EDTA 1 \
--EDTA_home ${EDTA_home} \
--species rice \
--skip_HiTE 1

# e.g., singularity run -B ${host_path}:${container_path} --pwd /HiTE HiTE.sif python main.py \
#--genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
#--outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
#--plant 1 \
#--BM_EDTA 1 \
#--EDTA_home /home/hukang/EDTA \
#--species rice \
#--skip_HiTE 1

# Check the "${output_dir}/BM_EDTA.log" file, you will find the following output:
Sensitivity: 0.8995
Specificity: 0.9700
Accuracy: 0.9354
Precision: 0.9665
FDR: 0.0335
F1 measure: 0.9318
```

Congratulations! You have completed the BM_RM2 and BM_EDTA experimental reproductions of HiTE.