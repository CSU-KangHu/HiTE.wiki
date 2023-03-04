# Run HiTE with Nextflow
## Method1
### Create a new environment
```sh
# install nextflow
1. conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# download HiTE
2. git clone https://github.com/CSU-KangHu/HiTE.git

# activate nextflow
3. conda activate nextflow
```
### Option 1: Run HiTE nextflow with Singularity
```sh
# If it is the first time you run with singularity (e.g., using -profile singularity), the following cmd will cache the dafault 
# singularity image (docker://kanghu/hite:2.0.3) to the --singularity_cache directory (default: local_singularity_cache) first.
# There will be a .img file in the --singularity_cache directory.

nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${genome} \
--outdir ${output_dir}

# The downloaded .img file can be used then, without being downloaded again:
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_cache local_singularity_cache \
--genome ${genome} \
--outdir ${output_dir}

# Or
# pull singularity image (once for all) before running the cmd. There will be a .sif file. 
singularity pull HiTE.sif docker://kanghu/hite:2.0.3

# run HiTE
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
docker pull docker://kanghu/hite:2.0.3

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

nextflow run ${pathTo/HiTE} -profile conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile conda \
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```

## Method2
### Install nextflow in an existing environment
```sh
# download HiTE
1. git clone https://github.com/CSU-KangHu/HiTE.git

# Find the **yml** file in the project directory and run
2. cd HiTE && conda env create --name HiTE -f environment.yml

# activate HiTE
3. conda activate HiTE

# install nextflow into HiTE
4. conda install -c conda-forge -c bioconda nextflow==22.10.6

# run HiTE nextflow
5. nextflow run ${pathTo/HiTE} --genome ${genome} --outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```