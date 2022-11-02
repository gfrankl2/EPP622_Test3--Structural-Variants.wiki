Welcome to the EPP622_Test3--Structural-Variants wiki!

Before we begin the structural variant analysis, we need to create our test directory.

`cd` into `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/` and create your personal test directory `mkdir <yourusername>`

Next, `cd` into your personal test directory.
```
cd <yourusername>
```
Next, we must access the raw data within the Sphinx server. We can do this through the use of a soft link. The raw data we need is located in:

Microcitrus australasica Scaffold 4 reference genome: 
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/Maustralasica_genome.4.fasta
```
PacBio HiFi reads: 
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_pacbio.4.fastq
```
Nanopore reads:
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq
