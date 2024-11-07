# Installation issues
**1. undefined symbol: Perl_xs_apiversion_bootcheck**

Type `RepeatMasker` in the conda HiTE virtual environment, and an error similar to the following occurred:

`undefined symbol: Perl_xs_apiversion_bootcheck`

This error is caused by the incompatibility between the local perl of the system and the perl installed by conda. 

**The solution is:** `export PERL5LIB=/`

# Usage issues
**1. Classification Failure**

If you encounter the following error in the console output log, please run the command that caused the error (e.g., `python .../Classifier.py --data ...`) to locate the actual issue.

![image](https://github.com/user-attachments/assets/cbe5c12f-2e9b-4fdb-98d5-a3cba4b4bc52)

**Solution:** We’ve observed that issues can vary for each user. For example, some users have encountered compatibility problems with `pandas` and `numpy`, typically due to conflicts between the system and conda environment versions. Please ensure that your conda environment for HiTE uses `numpy==1.19.5` and `pandas==1.4.4`.

Follow these steps to check the `numpy` and `pandas` versions in your conda HiTE environment:

```sh
(HiTE) hukang@bio1:~/test/HiTE$ python
Python 3.8.13 (default, Oct 21 2022, 23:50:54) 
[GCC 11.2.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import numpy as np
>>> print(np.__version__)
1.19.5
>>> import pandas as pd
>>> print(pd.__version__)
1.4.4
```

If the versions are incorrect, use the following commands to install the correct versions:

```sh
pip install numpy==1.19.5
pip install pandas==1.4.4
```

Additionally, some users have encountered permission issues. Please ensure that you run the following command to set the necessary permissions:

```bash
cd HiTE && chmod +x tools/* bin/NeuralTE/tools/* bin/LTR_FINDER_parallel-master/bin/LTR_FINDER.x86_64-1.0.7/ltr_finder
```


**2. High disk I/O**

HiTE uses blastn multiple times in different steps, such as generating TE sequences with coarse boundaries, which consumes a lot of disk I/O when the genome contains abundant TE instances.

**3. Long running time**

The runtime of the program depends on the size of the genome and the complexity of the repetitive regions.

**Solution**: We suggest increasing the number of CPU processors to reduce the runtime. Alternatively, you can split the genome into smaller batches by setting the `--chunk_size` parameter, e.g., `--chunk_size 200`. However, you should keep in mind that this may result in the loss of some low-copy TEs.