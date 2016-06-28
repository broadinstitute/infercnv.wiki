Controls can be used to describe natural variation that are common in control phenotypes and less interesting to include while visualizing CNVs associated with a disease phenotype. To best describe the use of reference samples, this tutorial walks through a typical analysis path with the example data. The only parameters that are changed are ones related to reference groups.

### 1. Analysis without reference groups.

First we run the quick start example but without an indication that reference samples are included (command below). In the figure below, we can see the program recognized that we did not designate reference samples because the top heat map is missing and all samples are included in the heat map of observations. The heat map gives a clue that there is heterogeneity in samples. In several genomic locations (including Chr1p, Chr6p, and Chr20q) the top section of the observation show relative increases in expression from the average sample, while the lower half shows relative decreases. Offline, with further investigation we find our data has normal populations.

```
./R/inferCNV.R --cutoff 4.5 --noise_filter 0.3 --pdf example_no_ref.pdf --vis_bound_threshold " -1,1" example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_no_ref.jpg)

### 2. Analysis with one reference group.

With knowledge our sample has normal populations, we add the --ref parameter with a path to the file holding the cell names that are in the expression matrix and are normals/controls to be used as a reference when viewing the other samples. This will cause several changes. First, an additional heat map will be added to the figure separating out the reference samples (the top heat map). Secondly, when the background signal is defined it is no longer the average of all studies but is the average of the reference samples. This is then removed from all samples. It is interesting to not that most of the signal in the observation samples seen in this figure is also seen in the first figure. This is just a cleaner, more accurate way of viewing the data.

As well, we see that there is heterogeneity in the reference samples. References samples in the lower section of the reference heat map show relative decreases from the average reference in Chr1 (middle), Chr6p, and Chr20q. These patterns are also seen in the observation cells and can not be uniquely associated with the observations (given the signal's existence in the reference).

```
./R/inferCNV.R --cutoff 4.5 --noise_filter 0.3 --pdf example_one_ref.pdf --ref example/example_refs.txt --vis_bound_threshold " -1,1" example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_one_ref.jpg)

### 3. Analysis with multiple (2) reference groups.

Text

```
./R/inferCNV.R --ref_groups "1:235,236:280" --cutoff 4.5 --noise_filter 0.3 --pdf example.pdf --ref example/example_refs.txt --vis_bound_threshold " -1,1" example/example_expression.txt example/example_genomic_positions.txt
```
![](https://github.com/broadinstitute/inferCNV/blob/master/example/example.jpg)
