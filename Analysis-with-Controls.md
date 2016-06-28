Controls can be used to describe natural variation that are common in normal phenotypes and less interesting in visualizing CNVs associated with a disease phenotype. To best describe the use of reference samples, this tutorial walks through a typical analysis path with the example data.

### 1. Analysis without reference groups.

Text

```
./R/inferCNV.R --cutoff 4.5 --noise_filter 0.3 --pdf example_no_ref.pdf --vis_bound_threshold " -1,1" example/example_expression_no_ref.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_no_ref.jpg)

### 2. Analysis with one reference group.

Text

```
./R/inferCNV.R --cutoff 4.5 --noise_filter 0.3 --pdf example_one_ref.pdf --ref example/example_refs.txt --vis_bound_threshold " -1,1" example/example_expression_one_ref.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_one_ref.jpg)

### 3. Analysis with multiple (2) reference groups.

Text

```
./R/inferCNV.R --ref_groups "1:235,236:280" --cutoff 4.5 --noise_filter 0.3 --pdf example.pdf --ref example/example_refs.txt --vis_bound_threshold " -1,1" example/example_expression.txt example/example_genomic_positions.txt
```
![](https://github.com/broadinstitute/inferCNV/blob/master/example/example.jpg)
