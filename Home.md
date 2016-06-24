## Quick Start
To use clone the git hub repo:

git clone https://github.com/broadinstitute/inferCNV.git

and then move into the inferCNV folder and call the following function: 

```
./R/inferCNV.R --ref_groups "1:235,236:280" --cutoff 4.5 --noise_filter 0.3 --pdf example.pdf --ref example/example_refs.txt --vis_bound_threshold " -1
,1" example/example_expression.txt example/example_genomic_positions.txt
```

This will run the test example data and should produce the below figure given a successful install.

## Requirements
- Python (2.X or 3.X)
- R (tested in R version 3.2.1)
- R libraries required include: RColorBrewer, gplots, optparse, logging

## Expectations
### Upstream
This tool works off of a matrix of single-cell RNA-Seq expression. Given fastq files, you will need to first align your sequences to your reference of 
choice. If your sequences do NOT contain special barcodes (like molecular tags or cell barcodes), a standard splice aligner may be appropriate. If spec
ial barcodes do exist, you will need to use an appropriate pipeline that is aware of your library construction. Currently, there is no recommendation f
or a tool to generate expression from your aligned bams; traditional population based RNA-Seq tools are the current option.

### Expression Matrix (Data matrix)
- The input data matrix is expected to be log(TPM+1). If your data is TPM data, use the --transform command line argument and the data will be transfor
ed from TPMs to log(TPM+1).
- The file should be tab delimited.
- It is also expected that the matrix will be genes (rows) by cells (columns) and that the gene and cells are labeled.
- Gene names in the expression matrix should match gene names in the genomic positions file.
- Please look at the example data for a small but accurate example.

### Genomic Positions
- This is a tab delimited file of 4 columns (gene name, contig/chr, start position, stop postion).
- Gene name should match the expression matrix row labels.
- This is used to order the expression data in genomic order.
- Contigs/chr will be ordered by first appearance in this file.
- Please look at the "toy" example data for a small but accurate example.


## Citation
Please use the following citation:

[Anoop P. Patel et al. Single-cell RNA-seq highlights intratumoral heterogeneity in primary glioblastoma. Science. 2014 Jun 20: 1396-1401](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4123637/)