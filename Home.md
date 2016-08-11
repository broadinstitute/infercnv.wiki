## Quick Start
To use clone the git hub repo:

```
git clone https://github.com/broadinstitute/inferCNV.git
```

and then move into the inferCNV folder and call the following function: 

```
./R/inferCNV.R \
  --ref_groups "1:235,236:280" \
  --cutoff 4.5 \
  --noise_filter 0.3 \
  --pdf quickstart.pdf \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  example/example_expression.txt example/example_genomic_positions.txt
```

This will run the test example data and should produce the below figure given a successful install.

## Requirements
- Python (2.X or 3.X)
- R (tested in R version 3.2.1 (2015-06-18) -- "World-Famous Astronaut")
- R libraries required include: GMD, ape, RColorBrewer, optparse, logging

## Expectations
### Upstream
This tool works off of a matrix of single-cell RNA-Seq expression.

Given fastq files, you will need to first align your sequences to your reference of choice. If your sequences do NOT contain special barcodes (like molecular tags or cell barcodes), a standard splice aligner may be appropriate. If special barcodes do exist, you will need to use an appropriate pipeline that is aware of your library construction. Currently, there is no recommendation for a tool to generate expression from your aligned bams; traditional population based RNA-Seq tools are the current option.


## Citation
Please use the following citation:

[Anoop P. Patel et al. Single-cell RNA-seq highlights intratumoral heterogeneity in primary glioblastoma. Science. 2014 Jun 20: 1396-1401](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4123637/)

This methodology was also used in:

[Tirosh I et al.Dissecting the multicellular ecosystem of metastatic melanoma by single-cell RNA-seq. Science. 2016 Apr 8;352(6282):189-96](http://www.ncbi.nlm.nih.gov/pubmed/27124452)