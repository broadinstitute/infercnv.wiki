## Rational

When exploring the visualization, often it is interesting to select groups of cells that have certain patterns. We allow the ability to automatically cut references and observations in to groupings. This is done by cutting the dendrogram of the sample clustering at the height that would make the specified number of groups. Additionally, we allow flexibility in how the observations are clustered (either by all genomic regions or by a specific contig; this contig must exist in your genome position file). Manipulating the clustering can generate different dendrograms and result in different groups.

### Reference Groups

Groups of reference (control/normal) samples can be given as an input file (--ref and --ref_groups) or can be requested to be made automatically during analysis (--ref_groups). Please note, reference groups dramatically affect the visualization. Each reference group's signal is removed from the observation. Read more [here](https://github.com/broadinstitute/inferCNV/wiki/Analysis-with-Controls).

### Observation Groups

Groups of observation samples can be made automatically with the --obs_groups argument. Here we request ### groups of observation using the example data. This results in two changes:

1. The color bar for the row changes coloring to indicate groups.
2. An file is output per observation group with sample (cell) membership (see output files in [file definitions](https://github.com/broadinstitute/inferCNV/wiki/File-Definitions)).

Example command and result:

```
./R/inferCNV.R \
  --ref_groups "1:235,236:280" \
  --cutoff 4.5 \
  --noise_filter 0.3 \
  --pdf example_auto_obs.pdf \
  --ref example/example_refs.txt \
  --vis_bound_threshold " -1,1" \
  --obs_groups 10 \
  example/example_expression.txt example/example_genomic_positions.txt
```

![]()

It cam be specified to cluster the observation only by a specific contig and not all genomic positions. This helps separate observations given a specific area of interest, here we show the command to make ### groups of observation based on clustering on the ### contig.

Example command and result:

```

```

![]()