SanXot scripts can optionally be used in ProteinClusterQuant in order to aggregate all the individual quantitative measurements, from PSMs (or from isotopologue ions in case of isotopologue quantitation) to peptide nodes, including the aggregation of the different technical and/or biological replicates.  
With this method, a weighted average is performed over each level in which the weight is inversely proportional to the variance of the values.  
In order to do this, PCQ needs SanXot scripts developed by the [Jesús Vázquez Cobos Proteomics Laboratory, CNIC, Spain](https://www.cnic.es/en/investigacion/cardiovascular-proteomics). These scripts, available under request.  
For more information about this method go to: [Mol Cell Proteomics. 2011 Jan;10(1):M110.003335. doi: 10.1074/mcp.M110.003335. Epub 2010 Aug 31.](http://www.ncbi.nlm.nih.gov/pubmed/20807836)  
   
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
If you get the following message, you need to install **matplotlib**:
```
Traceback (most recent call last):
  File "klibrate.py", line 4, in <module>
    import stats
  File "/home/myuser/PCQ/SanXot/stats.py", line 7, in <module>
    from numpy import *
ImportError: No module named numpy
```
Type:
```
 pip install matplotlib
```    
If you have python 2.7 and 3.5 installed in the same machine, you may instead need to use the command:
```
pip2.7 install matplotlib
```
If you get the following message, you need to install **Tkinter**:
```
/usr/lib64/python2.7/site-packages/matplotlib/font_manager.py:273: UserWarning: Matplotlib is building the font cache using fc-list. This may take a moment.
  warnings.warn('Matplotlib is building the font cache using fc-list. This may take a moment.')
Traceback (most recent call last):
  File "klibrate.py", line 4, in <module>
    import stats
  File "/home/salvador/PCQ/SanXot/stats.py", line 8, in <module>
    from pylab import *
  File "/usr/lib64/python2.7/site-packages/pylab.py", line 1, in <module>
    from matplotlib.pylab import *
  File "/usr/lib64/python2.7/site-packages/matplotlib/pylab.py", line 274, in <module>
    from matplotlib.pyplot import *
  File "/usr/lib64/python2.7/site-packages/matplotlib/pyplot.py", line 114, in <module>
    _backend_mod, new_figure_manager, draw_if_interactive, _show = pylab_setup()
  File "/usr/lib64/python2.7/site-packages/matplotlib/backends/__init__.py", line 32, in pylab_setup
    globals(),locals(),[backend_name],0)
  File "/usr/lib64/python2.7/site-packages/matplotlib/backends/backend_tkagg.py", line 6, in <module>
    from matplotlib.externals.six.moves import tkinter as Tk
  File "/usr/lib64/python2.7/site-packages/matplotlib/externals/six.py", line 199, in load_module
    mod = mod._resolve()
  File "/usr/lib64/python2.7/site-packages/matplotlib/externals/six.py", line 113, in _resolve
    return _import_module(self.mod)
  File "/usr/lib64/python2.7/site-packages/matplotlib/externals/six.py", line 80, in _import_module
    __import__(name)
ImportError: No module named Tkinter
```
Type:  
```
yum install tkinter
```
or
```
apt-get install python-tk
```
If you get the following message, you should install **scipy**:  
```
Traceback (most recent call last):
  File "klibrate.py", line 4, in <module>
    import stats
  File "/home/salvador/PCQ/SanXot/stats.py", line 9, in <module>
    from scipy.stats import norm
ImportError: No module named scipy.stats
```
Type:
```
 pip install scipy
```    
If you have python 2.7 and 3.5 installed in the same machine, you may instead need to use the command:
```
pip2.7 install scipy
```
If you get the following message, means that everything is properly setup: 
```
SanXoT v1.19 is a program made in the Jesus Vazquez Cardiovascular Proteomics
Lab at Centro Nacional de Investigaciones Cardiovasculares, used to perform
integration of experimental data to a higher level (such as integration from
peptide data to protein data), while determining the variance between them.
...
...
```
Try to run PCQ with SanXot enabled.  
If you get this runtime exception, you may have to login with the X11 enabled:
```
no display name and no $DISPLAY environment variable
```
So, to enable them:
```
ssh -X "your_login"
```
or go to [here](http://tldp.org/HOWTO/XDMCP-HOWTO/ssh.html) for more information.

(if you are connecting to a Linux machine from a Windows machine, you may need to use [Xming](https://sourceforge.net/projects/xming/))