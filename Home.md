## InferCNV: Inferring copy number variation from tumor single cell RNA-Seq data

InferCNV is used to explore tumor single cell RNA-Seq data to identify evidence for large-scale chromosomal copy number variations, such as gains or deletions of entire chromosomes or large segments of chromosomes.  This is done by exploring expression intensity of genes across positions of the genome in comparison to the average or a set of reference 'normal' cells.  A heatmap is generated illustrating the relative expression intensities across each chromosome, and it becomes readily apparent as to which regions of the genome are over-abundant or less-abundant as compared to normal cells (or the average, if reference normal cells are not provided).

InferCNV is one component of the TrinityCTAT toolkit focused on leveraging the use of RNA-Seq to better understand cancer transcriptomes. To find out more about Trinity CTAT please visit [TrinityCTAT.](https://github.com/NCIP/Trinity_CTAT/wiki)

## Quick Start (Mac/*NIX)
If installing using command line, download the [infercnv_0.1.tar.gz](https://github.com/broadinstitute/inferCNV/releases/download/v0.1/infercnv_0.1.tar.gz) associated with the [release](https://github.com/broadinstitute/inferCNV/releases).
Then use the following command on command line.

```
R CMD install infercnv_0.1.tar.gz
```

If installing in R, use the following command in R.

```
library("devtools")
install_github("broadinstitute/inferCNV")
```

and then move into the inferCNV folder and call the following function (MAC/*nix): 

```
cd inferCNV   

./scripts/inferCNV.R \
  --delim " " \
  --ref_groups "1:235,236:280" \
  --cutoff 4.5 \
  --noise_filter 0.3 \
  --output_dir quickstart \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  example/example_expression.txt example/example_genomic_positions.txt
```

This will run the test example data and should produce the figure at the bottom of this page.

## Quick Start (Windows)
Install the library as indicated above.

In the DOS command prompt move into the extracted folder using the "dir" command listing your location and the "cd" command for moving into folders. Once inside the extracted inferCNV folder run the example with the following command. This command assumes R 3.2.1 is installed and being used.

```
"C:\Program Files\R\R-3.2.1\bin\Rscript.exe" .\scripts\inferCNV.R --ref_groups "1:235,236:280" --delim " " --cutoff 4.5 --noise_filter 0.3 --output_dir quickstart --ref example\example_refs.txt --vis_bound_threshold " -1,1" example\example_expression.txt example\example_genomic_positions.txt
```

This will run the test example data and should produce the figure at the bottom of this page.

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

## Demo Example Figure

The following figure should be produced by the Quick Start instructions. This figure shows scRNA-Seq expression of oligodendroglioma with hallmark chr 1p and 19q deletions.
![](https://github.com/broadinstitute/inferCNV/blob/master/example/example.jpg)

## Next steps

Now that you've gotten the example to work, use the menu in the upper right to navigate to the more detailed descriptions and instructions for exploring your own data.

