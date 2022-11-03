# 1. Running minimap2

Now that we have our test directory and files completed, we can begin running minimap2 on our samples.

Ensure you are in the correct directory `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/gfrankl2`
Next, we need to run minimap on our pacbio and nanopore reads.

```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-hifi \
        --eqx \
        -o map-hifi.sam \
        -t 2 \
        Maustralasica_genome.4.fasta \
	microcitrus_australasica_pacbio.4.fastq
      
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-ont \
        --eqx \
        -o nanopore.sam \
        -t 6 \
        Maustralasica_genome.4.fasta \
	microcitrus_australasica_nanopore.4.fastq 
```
The output from running minimap should be `.sam` files. Let's `ls -lh` to ensure both `.sam` files were produced properly. Now, we can move into call the structural variants from both reads.

# 2. Calling structural variants 