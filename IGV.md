# 1. Downloading Files

In order to visualize our reads and reference genome in IGV, we need to secure copy the required files to our personal computer. We can do this with the `scp` function. First, we need to open a blank terminal. This terminal can be used to `scp` the files from our folder in the sphinx server onto our personal computer. 

```
scp gfrankl2@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/gfrankl2/*.sorted.bam .

scp gfrankl2@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/gfrankl2/*.sorted.bam.bai .

scp gfrankl2@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/gfrankl2/*.vcf .

scp gfrankl2@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/gfrankl2/*.fasta .
```
Now, open the downloads folder on your computer and check for the files we downloaded. 

# 2. Visualization with IGV
