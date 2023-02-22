# Nextflow of HiTE
## <a name="install"></a>Installation
* 没有安装HiTE

#### Download project 
```text
git clone https://github.com/CSU-KangHu/HiTE.git
```

Find the **yml** file in the project directory and run:
```text
conda env create --name HiTE -f environment.yml

conda activate HiTE
```

* 已经通过conda 安装HiTE
#### Install nextflow
```text
conda activate HiTE

conda install -c conda-forge -c bioconda nextflow==22.10.6
```