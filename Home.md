## Welcome to the ProteinClusterQuant wiki!

* ### Executing ProteinClusterQuant:  
ProteinClusterQuant software is a Java command line tool that can be run in two different modes: **analysis mode** or **comparison mode**.
    * **analysis mode**: this mode is the main execution mode of ProteinClusterQuant. It takes an input parameters file as input and performs the analysis. In order to run this mode, provide with the option `-f` the setup.properties file with the appropriate content ([[see analysis input parameter file section|Analysis input parameters file description]]):  
    `java -jar pcq.jar -f setup.properties`

    * **comparison mode**: the purpose of this mode is just to compare up to 3 protein-peptide networks generated with the `analysis mode`. In order to run this mode, add the option `-c` and change the setup.parameters file by a comparison_file.txt ([[see comparison input parameter file section|Comparison input parameters file description]]):   
    `java -jar pcq.jar -c -f comparison_file.txt`

* ### Input parameters files: 
  Depending on the execution mode a different input parameter file is needed:
    * **analysis mode**: [[AnalysisInput parameters file|Analysis input parameters file description]]
    * **comparison mode**: [[Comparison input parameters file|Comparison input parameters file description]]

* ### [[Classification schemata|Classification schemata]]

* ### [[XGMML output files|XGMML files]]



