# Installation issues
**1. undefined symbol: Perl_xs_apiversion_bootcheck**

Type `RepeatMasker` in the conda HiTE virtual environment, and an error similar to the following occurred:

`undefined symbol: Perl_xs_apiversion_bootcheck`

This error is caused by the incompatibility between the local perl of the system and the perl installed by conda. 

**The solution is:** `export PERL5LIB=/`

# Usage issues
**1. RepeatClassifier problem**

In the previous version of RepeatModeler2, such as 2.0.1, there was a small bug in RepeatClassifier that ignored the last sequence. This bug was resolved in version 2.0.3. However, after updating to version 2.0.3, I found that the programs that used to run smoothly were often stuck. After switching back to version 2.0.1, this problem will not occur.

**Solution**: I decided to still use RepeatModeler2, version 2.0.1. Before calling RepeatClassifier, add a sequence to the library file to be classified to solve this problem.