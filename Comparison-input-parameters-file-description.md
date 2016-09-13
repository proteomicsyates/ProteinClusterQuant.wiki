
Due to different networks are constructed from different data, it is difficult to compare these networks between them, because, for example, in case of protein nodes, one protein node in network 1 can be composed by protein A, protein B and protein C because they share all their peptides, and in network 2, due to the detection of a peptide unique to protein C, we will have protein A and protein B in one single protein node and protein C in another protein node.  

These situations are difficult to manage when we want to know which proteins or peptides are in common or different between two networks, and ProteinClusterQuant identify all these nodes as the same, in order to get a rough estimation of the comparison. ProteinClusterQuant comparison mode perform a comparison of different networks created by the analysis mode in order to detect which are the peptide nodes or protein nodes that are in common or are different between these networks. It basically construct a Venn diagram between the networks reporting the overlapping nodes and unique nodes.

### A template for this input parameter file can be downloaded [here](https://raw.githubusercontent.com/proteomicsyates/ProteinClusterQuant/master/ProtClusterQuant/network_comparison_input_file.txt).   


```
# Note: lines starting with '#' are ignored

######################################################
# Comparison type: Compare peptide nodes ('PEPTIDE_NODES') or protein nodes ('PROTEIN_NODES')
######################################################
comparison_type	PROTEIN_NODES

######################################################
# FDR threshold: only consider the entries with a FDR value greater than the threshold
######################################################
threshold	0.05

######################################################
# INPUT FILES TO COMPARE 
# Each file contains two columns, separated by a TAB.
# first column correspond with the name of the dataset
# second column correspond with the full path to the file corresponding to the FDR output file of a PCQ analysis, which typically is named as: 'prefix_FDR_sufix.txt' where prefix and sufix correspond to the input analysis parameters: 'output_prefix' and 'output_sufix'
######################################################
dataset1	/path_to_significance_files/prefix1_FDR_suffix1.txt
dataset2	/path_to_significance_files/prefix2_FDR_suffix2.txt
dataset3	/path_to_significance_files/prefix2_FDR_suffix2.txt
```

Where:
  * **comparison_type** indicates if the comparison is going to be performed at protein_node or peptide_node level
  * **threshold** indicates which portion of the datasets are taken into account in the comparison by defining a minimum FDR threshold.
  * `dataset1, dataset2 and dataset3` are arbitrary names assigned to each ones of the datasets to compare. They are separated by a TAB from the path where the output FDR file is located. Note that each dataset is indicated in a different line and that 2 or 3 datasets are allowed to be compared.