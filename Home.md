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