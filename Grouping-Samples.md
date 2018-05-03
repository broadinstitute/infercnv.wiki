## Rationale

When exploring the visualization, often it is interesting to select groups of cells that have certain patterns. We allow the ability to automatically cut references and observations in to groupings. This is done by cutting the dendrogram of the sample clustering at the height that would make the specified number of groups. Additionally, we allow flexibility in how the observations are clustered (either by all genomic regions or by a specific contig; this contig must exist in your genome position file). Manipulating the clustering can generate different dendrograms and result in different groups.

### Reference Groups

Groups of reference (control/normal) samples can be given as an input file (--ref and --ref_groups) or can be requested to be made automatically during analysis (--ref_groups). Please note, reference groups dramatically affect the visualization. Each reference group's signal is removed from the observation. Read more [here](https://github.com/broadinstitute/inferCNV/wiki/Analysis-with-Controls).

### Observation Groups

Groups of observation samples can be made automatically with the --obs_groups argument. Here we request 10 groups of observation using the example data. This results in two changes:

1. The row color bar (left) indicates sample groups. In this example seen at the bottom. This is unfortunately not too exciting with many small groups on the bottom. Read further for clustering with specific genomic regions to zoom in on groups.
2. A file is output per observation group with sample (cell) membership (see output files in [file definitions](https://github.com/broadinstitute/inferCNV/wiki/File-Definitions)).

Example command and result:

```
./scripts/inferCNV.R \
  --ref_groups "1:235,236:280" \
  --cutoff 4 \
  --noise_filter 0.3 \
  --output_dir example_auto_obs \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  --obs_groups 20 \
  --delim " " \
  example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_auto_obs.jpg)

It may be more affective to cluster the observations only by a specific contig and not all genomic positions. This helps separate observations given a specific area of interest, here we show the command to make 5 groups of observations based on clustering on the "2" contig found in the genomic positions file.

Example command and result:

```
./scripts/inferCNV.R \
  --ref_groups "1:235,236:280" \
  --cutoff 4 \
  --noise_filter 0.3 \
  --output_dir example_auto_contig_2 \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  --obs_groups 20 \
  --obs_cluster_contig 2 \
  --delim " " \
  example/example_expression.txt example/example_genomic_positions.txt
```

![](https://github.com/broadinstitute/inferCNV/blob/master/example/example_auto_contig_2.jpg)