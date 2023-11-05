## Prerequisites:
### Downloading Repbase Data
1. As Repbase is a paid database, you must download the Repbase data from [https://www.girinst.org/repbase/](https://www.girinst.org/repbase/) before reproducing our experiments. For example, download RepBase26.05.fasta.tar.
2. After downloading the data, copy the files **athrep.ref, cbrrep.ref, drorep.ref, maize.ref, oryrep.ref, and zebrep.ref** to the ${HiTE/library} directory. For instance, include **HiTE/library/oryrep.ref** to replicate experiments related to rice.

### Downloading Genome Data
Download the [Reference Genome](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/433/935/GCF_001433935.1_IRGSP-1.0/GCF_001433935.1_IRGSP-1.0_genomic.fna.gz) of Rice.

## Installing HiTE
[Installation Guide](https://github.com/CSU-KangHu/HiTE#install)

## Downloading EDTA
Download EDTA: `git clone https://github.com/oushujun/EDTA.git`

## 1. One-Step Execution and Replication of Benchmarking Results
```sh
python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 \
 --BM_RM2 1 \
 --BM_EDTA 1 \
 --EDTA_home ${EDTA_home} \
 --BM_HiTE 1 \
 --species rice #[dmel, rice, cb, zebrafish, maize, ath], set --plant 0 if you choose the non-plant species
 
 # Example command: python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1 \
 # --BM_RM2 1 \
 # --BM_EDTA 1 \
 # --EDTA_home /home/hukang/EDTA \
 # --BM_HiTE 1 \
 # --species rice

# The benchmarking results can be found at "${output_dir}/BM_RM2.log, ${output_dir}/BM_EDTA.log, ${output_dir}/BM_HiTE.log".
```

## 2. Step by Step
```sh
# 1. Run HiTE.
python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 # Set --plant 0 if you choose a non-plant species

 # Example command: python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1

# 2. Skip HiTE, and run the benchmarking method of RepeatModeler2 (BM_RM2)
python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 \
 --skip_HiTE 1 \
 --BM_RM2 1 \
 --species rice #[dmel, rice, cb, zebrafish, maize, ath], set --plant 0 if you choose the non-plant species
 
 # Example command: python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1 \
 # --skip_HiTE 1 \
 # --BM_RM2 1 \
 # --species rice

# The benchmarking results can be found at "${output_dir}/BM_RM2.log".


# 3. Skip HiTE, BM_RM2, and run the benchmarking method of EDTA (BM_EDTA)
python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 \
 --skip_HiTE 1 \
 --BM_RM2 0 \
 --BM_EDTA 1 \
 --EDTA_home ${EDTA_home} \
 --species rice #[dmel, rice, cb, zebrafish, maize, ath], set --plant 0 if you choose the non-plant species
 
 # Example command: python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1 \
 # --skip_HiTE 1 \
 # --BM_RM2 0 \
 # --BM_EDTA 1 \
 # --EDTA_home /home/hukang/EDTA \
 # --species rice

# The benchmarking results can be found at "${output_dir}/BM_EDTA.log".

# 4. Skip HiTE, BM_RM2, BM_EDTA, and run the benchmarking method of HiTE(BM_HiTE)
python main.py \
 --genome ${pathTo/genome}/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 --thread ${thread} \
 --outdir ${output_dir} \
 --plant 1 \
 --skip_HiTE 1 \
 --BM_RM2 0 \
 --BM_EDTA 0 \
 --EDTA_home ${EDTA_home} \
 --BM_HiTE 1 \
 --species rice #[dmel, rice, cb, zebrafish, maize, ath], set --plant 0 if you choose the non-plant species
 
 # Example command: python main.py \
 # --genome /home/hukang/EDTA/krf_test/rice/GCF_001433935.1_IRGSP-1.0_genomic.fna \
 # --thread 40 \
 # --outdir /homeb/hukang/KmerRepFinder_test/library/rice/ \
 # --plant 1 \
 # --skip_HiTE 1 \
 # --BM_RM2 0 \
 # --BM_EDTA 0 \
 # --EDTA_home /home/hukang/EDTA \
 # --BM_HiTE 1 \
 # --species rice

# The benchmarking results can be found at "${output_dir}/BM_HiTE.log".
```