# inferCNV on tumor subclusters

By default, inferCNV operates at the level of whole samples, such as all cells defined as a certain cell type derived from a single patient.  This is the fastest way to run inferCNV, but often not the optimal way, as a given tumor sample may have subpopulations with varied patterns of CNV.

By setting **infercnv::run(analysis_mode='subclusters')**, inferCNV will attempt to partition cells into groups having consistent patterns of CNV.  CNV prediction (via HMM) would then be performed at the level of the subclusters rather than whole samples.


The methods available for defining tumor subclusters will continue to be expanded.  We've currently had best success with using hierarchical clustering based methods.

## Tumor subclustering methods

### Tumor subclustering by partitioning hierarchical clustering trees

The parameters that impact the hierarchical clustering based tree partitioning include:

- 'infercnv::run(hclust_method='ward.D2')  : the clustering method to use.  All built-in R hclust methods are supported.  We find 'ward.D2' (default) to work best.

- 'infercnv::run(tumor_subcluster_partition_method='random_trees') : method used for partitioning the hierarchical clustering tree.  Options include ('random_trees', 'qnorm').  These are described further below.  Both methods rely on the 'infercnv::run(tumor_subcluster_pval=0.05)' setting for determining cut-points in the hierarchical tree.