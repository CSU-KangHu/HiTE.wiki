# Installation issues
**1. undefined symbol: Perl_xs_apiversion_bootcheck**

Type `RepeatMasker` in the conda HiTE virtual environment, and an error similar to the following occurred:

`undefined symbol: Perl_xs_apiversion_bootcheck`

This error is caused by the incompatibility between the local perl of the system and the perl installed by conda. 

**The solution is:** `export PERL5LIB=/`

# Usage issues
**1. RepeatClassifier problem**

In the previous version of RepeatModeler2, such as 2.0.1, there was a minor bug in RepeatClassifier that caused it to ignore the last sequence. This bug was fixed in version 2.0.3. However, after upgrading to version 2.0.3, I found that the programs that used to run smoothly often got stuck. Switching back to version 2.0.1 resolved this issue.

**Solution**: I have decided to continue using RepeatModeler2, version 2.0.1. Before running RepeatClassifier, I add an extra sequence to the library file being classified to address this problem.

**2. High disk I/O**

HiTE uses blastn multiple times in different steps, such as generating TE sequences with coarse boundaries, which consumes a lot of disk I/O when the genome contains abundant TE instances.

**3. Long running time**

The runtime of the program depends on the size of the genome and the complexity of the repetitive regions.

**Solution**: We suggest increasing the number of CPU processors to reduce the runtime. Alternatively, you can split the genome into smaller batches by setting the `--chunk_size` parameter, e.g., `--chunk_size 200`. However, you should keep in mind that this may result in the loss of some low-copy TEs.