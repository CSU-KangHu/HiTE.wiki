# Run HiTE with Nextflow
To run Nextflow, you will need a minimum of 36 threads. The recommended hardware requirements are as follows: 40 CPU processors and 128 GB of RAM.

## Method1
### Create a new environment
```sh
# install nextflow
1. conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# download HiTE
2. git clone https://github.com/CSU-KangHu/HiTE.git

# Grant execution permissions for the required tools.
3. cd HiTE && chmod +x tools/* bin/NeuralTE/tools/* bin/LTR_FINDER_parallel-master/bin/LTR_FINDER.x86_64-1.0.7/ltr_finder

# activate nextflow
4. conda activate nextflow
```
### Option 1: Run HiTE nextflow with Singularity
```sh
# If it is the first time you run with singularity (e.g., using -profile singularity), the following cmd will cache the dafault 
# singularity image (docker://kanghu/hite:3.2.0) to the --singularity_cache directory (default: local_singularity_cache) first.
# There will be a .img file in the --singularity_cache directory.

# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${genome} \
--outdir ${output_dir}

***
# The downloaded .img file can be used then, without being downloaded again:
# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_cache local_singularity_cache \
--genome ${genome} \
--outdir ${output_dir}

***
# pull singularity image (once for all) before running the cmd.
singularity pull HiTE.sif docker://kanghu/hite:3.2.0
# run HiTE
# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_name HiTE.sif \
--genome ${genome} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE \
#       -profile singularity \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```
### Option 2: Run HiTE nextflow with Docker
```sh
# pull docker image (once for all).
docker pull kanghu/hite:3.2.0

# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile docker \
--genome ${genome} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile docker \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```
### Option 3: Run HiTE nextflow with Conda
```sh
# Find the **yml** file in the project directory and run
cd HiTE
conda env create --name HiTE -f environment.yml

# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile conda \
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```

### Option 4: Run HiTE nextflow with HPC
It is currently possible to utilize HiTE on High-Performance Computing (HPC) clusters in slurm scheduling mode. Users need to modify the relevant configurations in the **nextflow.config** file to configure **hpc.params** accordingly.
```sh
# The options "--genome" and "--outdir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile hpc,conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile hpc,conda \
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```

## Method2
### Install nextflow in an existing environment
```sh
# download HiTE
1. git clone https://github.com/CSU-KangHu/HiTE.git

# Grant execution permissions for the required tools.
2. cd HiTE && chmod +x tools/* bin/NeuralTE/tools/* bin/LTR_FINDER_parallel-master/bin/LTR_FINDER.x86_64-1.0.7/ltr_finder

# Find the **yml** file in the project directory and run
3. cd HiTE && conda env create --name HiTE -f environment.yml

# activate HiTE
4. conda activate HiTE

# install nextflow into HiTE
5. conda install -c conda-forge -c bioconda nextflow==22.10.6

# run HiTE nextflow
# The options "--genome" and "--outdir" need to be specified as absolute paths.
6. nextflow run ${pathTo/HiTE} --genome ${genome} --outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```


# HiTE Nextflow Test Report
## Pipeline of HiTE nextflow
![pipeline_dag_2023-11-20_14-55-53](https://github.com/CSU-KangHu/HiTE/assets/22925278/21ae7154-5084-4464-b4b5-e299de9aae69)

* **EnvCheck**: Checks the software dependencies required.
* **splitGenome**: Segments the genome into independent chunks suitable for parallel processing across multiple nodes.
* **LTR**: Detects LTR transposons within the provided genome data.
* **OtherTE**: Identifies non-LTR transposons using homology searches.
* **merge_ltr_other**: A preliminary step ensuring the execution of LTR and homology-based non-LTR transposons before the TE identification process.
* **TE_identification**: Identifies non-LTR, TIR, and Helitron elements.
* **BuildLib**: Unwraps nested TEs and generates TE consensus sequences.
* **ClassifyLib**: Classifies TE consensus sequences utilizing RepeatClassifier.
* **annotate_genome**: Annotates the genome using identified TE families.
* **benchmarking**: Performs benchmarking replication.
* **CleanLib**: Deletes temporary files from the output directory.

## Resource Utilization Test
**Note**: due to the use of multiple processes in the process of nextflow, the memory displayed by nextflow is much higher than the real memory.
![image](https://user-images.githubusercontent.com/22925278/223437713-1e01aa1b-7dd6-488e-8c85-2dabe9946ea8.png)

<html>
    <table style="margin-left: auto; margin-right: auto;">
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438145-34bc2d22-40a3-41b6-b5e1-49b0524fa3db.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438196-56cf805f-b454-4c09-92c5-1af48182ae0b.png">
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438223-bacbd0ca-b2c0-4258-a55e-586fa162746c.png">    
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438244-a198ef29-b6ad-47de-a73b-656dbfb1d9f2.png">   
            </td>
        </tr>
        <tr>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438264-97b1acaf-b9fb-494f-9bd2-5d01f9da3686.png">
            </td>
            <td>
                <img src="https://user-images.githubusercontent.com/22925278/223438285-86aefc8b-478f-4290-b263-0e2160f6b6df.png">
            </td>
        </tr>
    </table>
</html>