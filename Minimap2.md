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
First, we must convert the `.sam` files produced in the previous step into `.sorted.bam` files. This is done in a few steps using the `samtools` function. We'll do them one at a time. 

```
spack load /r67sol

samtools view -b -@ map-hifi.sam  > map-hifi.bam

samtools sort -@ map-hifi.bam -o map-hifi.sorted.bam
```
This produced the `sorted.bam` file for our pacbio reads. Before we move forward, let's `ls -lh` and ensure the `map-hifi.sorted.bam` file looks good. 

Next, we need to follow the same steps to produce the `sorted.bam` file 
```
samtools view -b -@ 2 nanopore.sam > nanopore.bam

samtools sort -@ 2 nanopore.bam -o nanopore.sorted.bam
```
Like before, check the `nanopore.sorted.bam` file before we proceed.

Now that we have the `sorted.bam` files we can use the `sniffles` function to create `.vcf` files for both of the reads. 

# 3. Sniffles 
The `sniffles` function will use the `sorted.bam` files produced by `samtools` to produce a `.vcf` file. We can then use the `.vcf` files to find the exact amount of each variant in our reads. 

```
conda activate sniffles

sniffles --input map-hifi.sorted.bam --vcf map-hifi.vcf -t 2

sniffles --input nanopore.sorted.bam --vcf nanopore.vcf -t 2

conda deactivate
```
Like always, `ls -lh` to ensure our `.vcf` are correct.

# 4. Finding Structural Variants 

The steps above have allowed us to get our reads in a format where we can find the number of each type of structural variant. We will use the `grep` function to pull out each type of data from the `.vcf` files.
```
grep -c '<DEL>' *map-hifi.vcf -2000
grep -c '<DUP>' *map-hifi.vcf -30
grep -c '<INS>' *map-hifi.vcf -19
grep -c '<INV>' *map-hifi.vcf -126
grep -c '<BND>' *map-hifi.vcf -0

grep -c '<DEL>' *nanopore.vcf -1781
grep -c '<DUP>' *nanopore.vcf -10
grep -c '<INS>' *nanopore.vcf -17
grep -c '<INV>' *nanopore.vcf -62
grep -c '<BND>' *nanopore.vcf -0
```
Now that we have information on each type of variant for our two reads, we can use IGV to visualize our data. This is an important step in comparing the data we received to what we expect to see. 