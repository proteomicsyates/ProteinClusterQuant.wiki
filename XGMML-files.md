**[XGMML files](https://en.wikipedia.org/wiki/XGMML)** (the e**X**tensible **G**raph **M**arkup and **M**odeling **L**anguage) are files that can be opened in [Cytoscape](http://cytoscape.org/).  
  
Each XGMML file contain a protein-peptide network, that can contain more than one protein cluster or connected component. 

In order to open the network in Cytoscape:    
`1. Open Cytoscape.`  
`2. Click on Import Network From File.`  
`3. Select the XGMML file you want to open. Then, the file will be loaded.`  
`4. Click on Apply Preferred Layout in order to see the network properly in the screen.`  

Once you open the file, you can zoom in and zoom out to look for particular clusters and nodes.  
You can also use the **search** button on the top right in order to search for particular protein, peptides or any associated feature.  
The following table shows which are the features that are encoded in the network and therefore are searchable through  the Cytoscape search feature:  

Nodes table | Peptide | Protein | Description
:--: | :--: | :--: | :--: |
SUID| NUMBER | NUMBER | Set User ID |
ACC |  | Protein Accession Number | Protein Accession number. Unique identifier for the protein sequence. If the protein node contains more than one protein, they will be listed separated by spaces. |
Classification1Case |   | Number 0-7 | See Classification Schema |
Classification2Case | |	NUMBER 1-7 |	See Classification Schema |
conclusiveProtein | 	|	true (1) / false (0) |	TRUE if the protein is linked to a unique peptide node |
conclusiveProteinNode	| |	true (1) / false (0) | TRUE if the protein node is linked to a unique peptide node |	
FDR | DECIMAL NUMBER | | Quantification False Discovery Rate associated with the peptide node ratio. |
finalRatio |	DECIMAL NUMBER	| | Final ratio	of the peptide node, **log2 transformed** |
GeneName		NAME OF GENE	Name of the gene
heavyIons	NUMBER		Number of heavy ios associated with the peptide
ID		ID OF PROTEIN	Accession Number, unique identifier for the protein sequence
ionCount	NUMBER		Number of Ion Counts from the peptide
isProtein	0	1	0 if Peptide, 1 if Protein
lightIons	NUMBER		Number of Light Ionss from the peptide
name	PEPTIDE SEQUENCES	PROTEIN IDENTIFICATION	Accession Number, unique identifier for the protein sequence
numConnectedPeptideNodes		NUMBER	Number of Connected peptide nodes associated with the protein
numConnectedProteinNodes	NUMBER		Number of Connected protein nodes associated with the peptide
numMSRuns	NUMBER		Number of MS runs for the peptide
numPeptideSequences	NUMBER		
numPeptideSequencesInProteins		NUMBER	Number of peptide sequences in the protien
numProteins	NUMBER	NUMBER	
numPsms	NUMBER		
numPsmsInProtein		NUMBER	Number ofPSMs associated with the protein
PCQ_ID	PEPTIDE SEQUENCES		
PeptideSequences	PEPTIDE SEQUENCES		Peptide Sequence
ProteinDescription		DESCRIPTOIN OF PROTEIN	
selected	FALSE	FALSE	
shared name	PEPTIDE SEQUENCES	PROTEIN IDENTIFICATION	Either Accesion Number of protein or Peptide Sequence
significant	0		0 for No, 1 for Yes
Species		SPECIES	Species protein derives from
UniprotKB		PROTEIN IDENTIFICATION	Accession Number, unique identifier for the protein sequence
uniquePeptide	0		0 for No, 1 for Yes
uniquePeptideNode	1		0 for No, 1 for Yes
Variance	DECIMAL NUMBER		
Weight	DECIMAL NUMBER		


