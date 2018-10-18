
# Output Files

A directory of output files is generated per run. This output directory can be found in the same location as the output pdf and is named the same name as the output pdf (excluding the extension). Several files are provided in the directory to enable further analysis.

Please let us know if there are other files that would be helpful as you explore your results!

### expression_pre_vis_transform.txt

This is the expression matrix after all data manipulation except the last transform for data visualization. The last step of preparing data for visualization allows one to bound measurements (using the --vis_bound_threshold argument). Although helpful in making visualization more vivid in the presence of outliers, this may not be as appropriate for additional analysis. The matrix before this bounding is given here.
### observations.txt

All observations and associated measurements as shown in the visualization.

### references.txt
_(Optional, only generated when reference cells are indicated)_

All references and associated measurements as shown in the visualization.

### *_members.txt

If groups of observation are generated (for instance, by the --obs_groups argument), the names of samples (cells) in each group of observations are recorded in separate files. The file names indicate the cluster group and the method observations were clustered. "General" indicates clustering using all genomic positions; a contig name indicates clustering just by that contig (see --obs_cluster_contig).

### observation_groupings.txt

If groups of observations are generated (for instance by the --obs_groups argument), sample (cell) name, cluster membership, and color (shown in the figure) are recorded here.

### observations_dendrogram.txt

A newick output of the observation matrix dendrogram so that it can be reconstructed.