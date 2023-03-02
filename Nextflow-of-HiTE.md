# Nextflow of HiTE
## <a name="install"></a>Installation
* 安装Nextflow
#### Install nextflow
```sh
# create a new environment and install nextflow in it
conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# or install nextflow in an existing environment
conda activate HiTE
conda install -c conda-forge -c bioconda nextflow==22.10.6
```
* 下载HiTE
```sh
git clone https://github.com/CSU-KangHu/HiTE.git
```

## <a name="run"></a>使用Nextflow运行HiTE

* 处于新创建的nextflow虚拟环境内
```sh

# e.g., nextflow run /public/home/hpc194701009/HiTE 
#       -profile conda 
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