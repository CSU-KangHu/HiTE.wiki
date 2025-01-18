# Run HiTE with Nextflow

## Method1
### Create a new environment
```sh
# install nextflow
1. conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# download HiTE
2. git clone https://github.com/CSU-KangHu/HiTE.git

# Grant execution permissions for the required tools.
3. cd HiTE && python configure.py

# activate nextflow
4. conda activate nextflow
```
### Option 1: Run HiTE nextflow with Singularity
```sh
# If it is the first time you run with singularity (e.g., using -profile singularity), the following cmd will cache the dafault 
# singularity image (docker://kanghu/hite:3.2.0) to the --singularity_cache directory (default: local_singularity_cache) first.
# There will be a .img file in the --singularity_cache directory.

# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

***
# The downloaded .img file can be used then, without being downloaded again:
# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_cache local_singularity_cache \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

***
# pull singularity image (once for all) before running the cmd.
singularity pull HiTE.sif docker://kanghu/hite:3.2.0
# run HiTE
# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_name HiTE.sif \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

# e.g., nextflow run /public/home/hpc194701009/HiTE \
#       -profile singularity \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --out_dir /public/home/hpc194701009/HiTE/demo/test \
#       --threads 40
```
### Option 2: Run HiTE nextflow with Docker
```sh
# pull docker image (once for all).
docker pull kanghu/hite:3.2.0

# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile docker \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile docker \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --out_dir /public/home/hpc194701009/HiTE/demo/test \
#       --threads 40
```
### Option 3: Run HiTE nextflow with Conda
```sh
# Find the **yml** file in the project directory and run
cd HiTE
conda env create --name HiTE -f environment.yml

# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile conda \
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --out_dir /public/home/hpc194701009/HiTE/demo/test \
#       --threads 40
```

### Option 4: Run HiTE nextflow with HPC
It is currently possible to utilize HiTE on High-Performance Computing (HPC) clusters in slurm scheduling mode. Users need to modify the relevant configurations in the **nextflow.config** file to configure **hpc.params** accordingly.
```sh
# The options "--genome" and "--out_dir" need to be specified as absolute paths.
nextflow run ${pathTo/HiTE} -profile hpc,conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--out_dir ${output_dir} \
--threads ${threads}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile hpc,conda \
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE \
#       --queueSize 26 --qos 'cpuq' --partition 'cpuQ' \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --out_dir /public/home/hpc194701009/HiTE/demo/test \
#       --threads 40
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
# The options "--genome" and "--out_dir" need to be specified as absolute paths.
6. nextflow run ${pathTo/HiTE} --genome ${genome} --out_dir ${output_dir} --threads ${threads}

# e.g., nextflow run /public/home/hpc194701009/HiTE \
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa \
#       --out_dir /public/home/hpc194701009/HiTE/demo/test \
#       --threads 40
```