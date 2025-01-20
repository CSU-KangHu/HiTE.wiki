Currently, there are very few tools capable of annotating large genomes. Here, we provide a method to annotate large genomes using HiTE — running HiTE with Nextflow on an HPC (Slurm) system.

### 1. Installation of Nextflow and HiTE
If you already have HiTE installed, you can skip steps 2, 3, 4, and 6.

```sh
# Install Nextflow
1. conda create -n nextflow -c conda-forge -c bioconda nextflow==22.10.6

# Download HiTE
2. git clone https://github.com/CSU-KangHu/HiTE.git

# Grant execution permissions for the required tools
3. cd HiTE && python configure.py

# Activate the changes
4. source ~/.bashrc  # or open a new terminal

# Activate the Nextflow environment
5. conda activate nextflow

# Set up the HiTE environment
6. conda env create --name HiTE -f environment.yml
```

### 2. Configure Nextflow HPC Parameters
Modify the `HiTE/nextflow.config` file as follows:

```markdown
hpc { // General HPC configuration
    params {
        // HPC Slurm default parameters
        qos = 'resq'
        partition = 'resQ'
        queue = partition
        processors = 40
        memory = '100.GB'
        time = '50.h'
        ...
        account = 'xxx'
        queueSize = 5  // Maximum number of jobs to submit
        ...
    }
}

# Please consult your HPC platform to adjust the above parameters.
# For large and complex genomes, consider increasing the `time` parameter to avoid unexpected termination due to runtime limits.
```

### 3. Create a Run Script
For example, to run HiTE on the genome of *Alisma plantago-aquatica* (> 9 GB):

```sh
#!/bin/bash
HiTE_home=/public/home/xxx/HiTE

# Alisma genome
genome=/public/home/xxx/large_genome/GCA_963693085.1_laAliPlan1.1_genomic.fna
out_dir=/public/home/xxx/HiTE_lib/Alisma_nf

/usr/bin/time -v nextflow run ${HiTE_home}/main.nf \
 -profile hpc,conda \
 --conda_name ${HiTE_env_path} \
 --queueSize ${queueSize} --qos ${qos} --partition ${partition} \  # You can also modify queueSize, qos, and partition here
 --genome ${genome} \
 --out_dir ${output_dir} \
 --threads ${threads} \
 --annotate ${annotate} \
 --miu ${miu}

# Example:
# /usr/bin/time -v nextflow run ${HiTE_home}/main.nf \
# -profile hpc,conda \
# --conda_name /public/home/xxx/miniconda3/envs/HiTE \
# --queueSize 26 --qos 'cpuq' --partition 'cpuQ' \
# --genome $genome \
# --out_dir ${out_dir} \
# --plant 1 \
# --threads 48 \
# --annotate 1 \
# --miu 3e-8
```

### 4. Runtime Breakdown
The runtime consists of three main phases:

- **LTR-RT Detection (~4 days)**: This phase scans the entire genome directly and currently supports only single-node execution.
- **Other TE Detection (<1 day)**: The genome is pre-masked using the LTR-RT detection results. Other TEs are detected based on the masked genome, which is split into chunks (default: 400 MB per chunk). For a 9 GB genome, this results in 23 chunks. Nextflow runs each chunk in parallel across nodes. With a `queueSize` of 26, all chunks are processed simultaneously.
- **Genome Annotation (~4 hours)**: For the 9 GB genome, we generated a 62 MB TE library, with LTR-RT accounting for 58 MB. Annotating such a large library with RepeatMasker typically takes several days. To optimize this, we parallelized the annotation process using Nextflow. The genome is split into 400 MB chunks, and after annotating each chunk, the results are merged. We compared the Nextflow-parallelized annotation results with single-node results and found them to be nearly identical.

### 5. Annotation Results
The annotation results from HiTE can be downloaded from the following link:  
[https://drive.google.com/file/d/1B25ez72j4RJmVHAuAggmD7O8m3_e3oy9/view?usp=sharing](https://drive.google.com/file/d/1B25ez72j4RJmVHAuAggmD7O8m3_e3oy9/view?usp=sharing)  

The *Alisma plantago-aquatica* genome is predominantly composed of LTRs:
- LTR/Gypsy: 44.01%
- LTR/Copia: 16.86%
- TIR: 8.88%
- LINE: 3.98%
- Unknown: 7.90%

![image](https://github.com/user-attachments/assets/6967fc8f-bc45-4aee-bad5-d561515c2c7a)
