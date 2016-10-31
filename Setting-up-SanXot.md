SanXot scripts can optionally be used in ProteinClusterQuant in order to aggregate all the individual quantitative measurements, from PSMs (or from isotopologue ions in case of isotopologue quantitation) to peptide nodes, including the aggregation of the different technical and/or biological replicates.  
With this method, a weighted average is performed over each level in which the weight is inversely proportional to the variance of the values.  
In order to do this, PCQ needs SanXot scripts developed by the [Jesús Vázquez Cobos Proteomics Laboratory, CNIC, Spain](https://www.cnic.es/en/investigacion/cardiovascular-proteomics). These scripts, available under request.  
Here we show how to setup SanXot scripts into the PCQ analysis software:  
  
1. Once you have got the scripts, save them into a folder the computer you are going to run PCQ, for example at '/home/myuser/SanXot'.
2. In the analysis [[input parameter file|Analysis-mode-and-input-parameters#a-template-for-this-input-parameter-file-can-be-downloaded-here]], you may specify the following parameters as:
    * performRatioIntegration = TRUE    
    * sanxotPath =  /home/myuser/SanXot  
    * outliersRemovalFDR = 0.01  
    * significantFDRThreshold = 0.05  
3. You should satisfy the dependencies of the SanXot scripts. Here is some help in order to run the Python (not compiled) version of the scripts:  
    * Install Python 2.7 in your computer. If possible you can install the [Anaconda Python]  (https://www.continuum.io/downloads) package which already contains a lot of required dependencies.  
    * In order to be sure that all the SanXot dependencies are satisfied:  
Go to the command line and type:  
```
python --version
```
You should get the version of the installed python as:  
```
python 2.7.xxxx
```

Then, go to the folder where the SanXot scripts are and type:
```
python klibrate.py
```
If you get the following message:
```
Traceback (most recent call last):
  File "klibrate.py", line 4, in <module>
    import stats
  File "/home/myuser/PCQ/SanXot/stats.py", line 7, in <module>
    from numpy import *
ImportError: No module named numpy
```
you should install some dependencies:
```
 pip install matplotlib
```    
If you have python 2.7 and 3.5 installed in the same machine, you may instead need to use the command:
```
pip2.7 install matplotlib
```

```
yum install tkinter
```
or
```
apt-get install python-tk
```