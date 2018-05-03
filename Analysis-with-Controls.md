Controls can be used to describe natural variation that is common in control samples and less interesting to include while attempting to visualize CNVs associated with a disease phenotype. To best describe the use of these controls (or reference cells), this tutorial walks through a typical analysis path with example data. The only parameters that are changed are ones related to reference groups.

### 1. Analysis without reference groups.

First we run the quick start example but without an indication that reference cells are included (command below). In the figure below, we can see the program recognized that we did not designate reference cells because the top heat map is missing and all cells are included in the heat map of observations. The heat map gives a clue that there is heterogeneity in cells. In several genomic locations (including Chr1p, Chr6p, and Chr20q) the top section of the observation show relative increases in expression from the average cell, while the lower half shows relative decreases. Offline, with further investigation, we find our data has normal populations of cells.

```
./scripts/inferCNV.R \
  --cutoff 4 \
  --noise_filter 0.3 \
  --output_dir example_no_ref \
  --vis_bound_threshold " -1,1" \
  --delim " " \
  example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_no_ref.jpg)

### 2. Analysis with one reference group.

With knowledge our study contains normal populations, we add the --ref parameter with a path to a file holding the cell names (as they are named in the expression matrix)([File Definitions](https://github.com/broadinstitute/inferCNV/wiki/File-Definitions)). These cells will be considered normals/controls to be used as a reference when viewing the other cells (command below). This will cause several changes. First, an additional heat map will be added to the figure separating out the reference cells (the top heat map). Secondly, when the background gene signal is defined it is no longer the average gene within cells but the average gene within the reference cells. This is then removed from all cells. It is interesting to note that most of the signal in the observation cells seen in this figure is also seen in the first figure. This is just a cleaner, more accurate way of viewing the data.

As well, we see that there is heterogeneity in the reference cells. References cells in the lower section of the reference heat map show relative decrease from the average reference in Chr1 (middle), Chr6p, and Chr19q. These patterns are also seen in the observation cells and can not be uniquely associated with the observations (given the signal's existence in the reference).

```
./scripts/inferCNV.R \
  --cutoff 4 \
  --noise_filter 0.3 \
  --output_dir example_one_ref \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  --delim " " \
  example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_one_ref.jpg)

### 3. Analysis with multiple (2) reference groups.

Our goal is to visualize signal in the observation cells not found in the reference cells. With the knowledge that there are two groups of reference cells, we need to tell the program to remove the signal from both groups (command below). We add the --ref_groups parameter. This parameter expects indices (starting at 1) of cells in groups delimited by a comma. Each group is described with a starting index, a ":", and an ending index. --ref_groups "1:235,236:280" can be interpreted as two groups of cells; the first group starting at index 1 and spanning to index 235 and a second group starting at index 236 and spanning to index 280. These indices relate to the --ref file **NOT** the matrix. This gives you more control of your reference groups with easier editing.

With this change we see the reference heat map to be generally devoid of color, indicating background signal has been reasonably removed. Relative decreases from both reference groups in the observation data do still exist in Chr1p, and Chr19q but Chr6p decreases are no longer shown. Chr6p was removed due to observed decreases being the same magnitude as decreases found in the second reference group; Chr19q and Chr6p are decreased more than the references and, even after correction, are seen. Other patterns are also shown in the figure, this tutorial focused on specific features to describe how reference groups work.

```
./scripts/inferCNV.R \
  --ref_groups "1:235,236:280" \
  --cutoff 4 \
  --noise_filter 0.3 \
  --output_dir example_two_ref \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  --delim " " \
  example/example_expression.txt example/example_genomic_positions.txt
```
![](https://github.com/broadinstitute/inferCNV/blob/master/example/example.jpg)
