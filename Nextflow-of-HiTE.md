# Nextflow of HiTE
## <a name="install"></a>Installation
* 没有安装HiTE

#### Download project 
```sh
git clone https://github.com/CSU-KangHu/HiTE.git
```

Find the **yml** file in the project directory and run:
```sh
conda env create --name HiTE -f environment.yml

conda activate HiTE
```

* 安装Nextflow
#### Install nextflow
```sh
conda activate HiTE

conda install -c conda-forge -c bioconda nextflow==22.10.6
```

* 使用Nextflow运行HiTE
```sh
nextflow run ReferenceMode/main.nf -profile conda --conda_name /public/home/hpc194701009/anaconda3/envs/HiTE --genome /public/home/hpc194701009/HiTE/demo/genome.fa --thread 40 --outdir /public/home/hpc194701009/HiTE/demo/test --plant 0
```