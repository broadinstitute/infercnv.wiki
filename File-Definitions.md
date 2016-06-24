There are several files that may be needed depending on the analysis. These files are described here.

### Expression Matrix (Data matrix)
- The input data matrix is expected to be log(TPM+1). If your data is TPM data, use the --transform command line argument and the data will be transformed from TPMs to log(TPM+1).
- The file should be tab delimited.
- It is also expected that the matrix will be genes (rows) by cells (columns) and that the gene and cells are labeled.
- Gene names in the expression matrix should match gene names in the genomic positions file.
- Please look at the example data for a small but accurate example.

### Genomic Positions
- This is a tab delimited file of 4 columns (gene name, contig/chr, start position, stop position).
- Gene name should match the expression matrix row labels.
- This is used to order the expression data in genomic order.
- Contigs/chr will be ordered by first appearance in this file.
- Please look at the "toy" example data for a small but accurate example.