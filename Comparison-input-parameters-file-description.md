### A template for this input parameter file can be downloaded [here](https://raw.githubusercontent.com/proteomicsyates/ProteinClusterQuant/master/ProtClusterQuant/network_comparison_input_file.txt).   

ProteinClusterQuant comparison mode uses an input parameter file that is a very simple text file containing the following information:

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
  * `dataset1, dataset2 and dataset3` are arbitrary names assigned to each ones of the datasets to compare. They are separated by a TAB from the path where the output FDR file is located.