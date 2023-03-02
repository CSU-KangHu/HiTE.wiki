# Run HiTE with Nextflow
## Method1
### create a new environment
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
--genome ${genome} 
--thread ${thread} 
--outdir ${output_dir}

# The downloaded .img file can be used then, without being downloaded again:
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_cache local_singularity_cache \
--genome ${genome} \
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE 
#       -profile singularity
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```
### Option 2: Run HiTE nextflow with Docker
```sh
# pull docker image (once for all).
docker pull docker://kanghu/hite:2.0.3

nextflow run ${pathTo/HiTE} -profile docker \
--genome ${genome} \
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile docker 
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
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
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile conda 
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```
## <a name="install"></a>Installation
### Install nextflow
```sh
# create a new environment and install nextflow in it
conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# or install nextflow in an existing environment
conda activate HiTE
conda install -c conda-forge -c bioconda nextflow==22.10.6
```
* Download HiTE
```sh
git clone https://github.com/CSU-KangHu/HiTE.git
```

## <a name="run"></a>使用Nextflow运行HiTE

* 处于新创建的nextflow虚拟环境内
```sh
# 1.Run HiTE nextflow with Singularity
# If it is the first time you run with singularity (e.g. using -profile singularity), the following cmd will cache the dafault 
# singularity image (docker://kanghu/hite:2.0.3) to the --singularity_cache directory (default: local_singularity_cache) first. There will 
# be a .img file in the --singularity_cache directory.

nextflow run ${pathTo/HiTE} -profile singularity \
--genome ${genome} 
--thread ${thread} 
--outdir ${output_dir}

# The downloaded .img file can be used then, without being downloaded again:
nextflow run ${pathTo/HiTE} -profile singularity \
--singularity_cache local_singularity_cache \
--genome ${genome} \
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE 
#       -profile singularity
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
#       --outdir /public/home/hpc194701009/HiTE/demo/test

# 2.使用docker运行HiTE nextflow
# pull docker image (once for all).
docker pull docker://kanghu/hite:2.0.3

nextflow run ${pathTo/HiTE} -profile docker \
--genome ${genome} \
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE 
#       -profile conda 
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
#       --outdir /public/home/hpc194701009/HiTE/demo/test

# 3.使用conda 运行HiTE nextflow
nextflow run ${pathTo/HiTE} -profile conda \
--conda_name ${HiTE_env_path} \
--genome ${genome} \
--thread ${thread} \
--outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE -profile conda 
#       --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40 
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```

* 处于conda创建的HiTE虚拟环境内(需要[创建conda HiTE虚拟环境](https://github.com/CSU-KangHu/HiTE#install_conda))
```sh
nextflow run ${pathTo/HiTE} --genome ${genome} --thread ${thread} --outdir ${output_dir}

# e.g., nextflow run /public/home/hpc194701009/HiTE 
#       --genome /public/home/hpc194701009/HiTE/demo/genome.fa 
#       --thread 40
#       --outdir /public/home/hpc194701009/HiTE/demo/test
```