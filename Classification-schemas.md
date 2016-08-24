When analyzing protein pairs, two different schemata were used:  
+ [[Classification schema 1|Classification schemas#classification schema 1]]
+ [[Classification schema 2|Classification schemas#classification schema 2]]
  
### Classification schema 1:   
+ The **classification schema 1** separates out all of the possible outcomes of protein pairing based on statistical testing.  
    + This type of classification was made to take infinity values (+INF or –INF) into account.  
    + The classification schema can analyze and categorize protein pairs of which peptide nodes are all infinities, infinities mixed with ratio values, and all ratio values.  
    + It does not further consider protein pairs of which one of the peptide nodes has not been quantified (Classification case 5).  
    + **Protein pairs are then further classified according to the presence of peptide nodes with a significant different ratio value**.  Significantly different can be a peptide node that is unique to only one of the protein nodes in a protein pair (Classification code 3) or shared by both protein nodes (Classification codes 6-7).  Alternatively, none of the peptide nodes may differ significantly.  
  
Classification code | Description| Is inconsistent?|
:--: | :-- | :--: |
0|	Having ratios but not significantly different.|	FALSE|
1|	All are infinities, same sign. No ratios.|	TRUE|
2|	Mix of ratios and infinities.|	TRUE|
3|	Some unique peptide node or both are significantly different.|	TRUE|
4|	Not classified. It may have a mix of infinities.	|FALSE|
5|	Some missing value (not quantified).|	FALSE|
6|	Shared peptide node is significantly different and it may be explained by a third protein node.|	TRUE|
7|	Shared peptide node is significantly different and it is not shared by a third protein node.|	TRUE|


### Classification schema 2:  
+ The **classification schema 2** separate out all of the possible outcomes of protein pairing based on a **user-defined cutoff threshold**.  
    + Because statistical testing requires repeated measurements within each peptide node, it is **more applicable to data sets with many repeated peptide measurements** and in which measurements with an infinity value are rare.
    + The **outcome** of the statistical test is **binary**, there is either a significantly different ratio value associated with one of the three peptide nodes in one cluster (Classification cases 1-4) or not (Classification cases 6-7).
    + In case a significantly different peptide node is present, protein pairs are further distinguished based on the peptide node’s connectivity: one edge (unique) (Classification codes 3 and 4) or two edges (shared) or three or more edges (shared by a third or more protein nodes).
    + In case of having a **significant shared peptide** in the protein pair, **a connectivity of more than two edges can explain the shared peptide node’s significance** within the protein pair analyzed (Classification code 2). **If only two edges are identified, the ratio measurement of the shared peptide node remains unexplained** (Classification code 1).  Thus it is either an incorrect measurement or caused by an additional protein edge not identified in the experiment and thus remains unexplained.  
   + In classification schema 1 **significance is defined by a minimal value threshold that is set by the user** ([[thresholdForSignificance|Input-parameters-description#protein-pair-analysis-parameters]] parameter).  


Classification code | Description| Is inconsistent?|
:--: | :-- | :--: |
1	|Shared peptide is significantly different and is not shared by other protein.|	FALSE|
2|	Shared peptide is significant and is shared by other protein.	|TRUE|
3|	Unique peptide is significantly different, or different between the two unique peptides is larger than threshold.|	TRUE|
4|	Both unique peptides are significantly different and shared peptide is significantly different in between.|	TRUE|
5|	Error. This should not happen.|	FALSE|
6|	There is not a significant difference. Difference between unique peptides is less than threshold.	|FALSE|
7|	Not classified. There is not enough data, i.e. some of the unique peptide nodes are missing.	|TRUE|
 
