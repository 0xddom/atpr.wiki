The Autopsy integration is made by using two plugins. One of the plugins focus in find text files and the other one is used in the analysis of this files. 

## Copy plugin files

The first step is copying our plugins, located in the folder _autopsyModules_, inside the autopsy plugins folder. You can access to this folder clicking on _Tools > Python plugins_.

[![plugins.png](https://s17.postimg.org/m5ecubd8f/plugins1.png)](https://postimg.org/image/xuicia46z/)

Simply copy and paste the two folders of _autopsyModules_ inside _python_modules_

## Text Files Finder

Autopsy module for finding text files with following extensions:
* doc
* docx
* pdf
* txt

[![autopsyFileTextSearch.png](https://s14.postimg.org/ml0xny6sx/autopsy_File_Text_Search.png)](https://postimg.org/image/aj5jtsxkd/)

After launch te plugin you can see the result files in Interesting Items menu. 

[![textFiles.png](https://s18.postimg.org/skzm7ij3d/text_Files.png)](https://postimg.org/image/56rmvl15x/)

A folder called TextFiles located in the ModuleOutput folder of your case will be generated. This folder contains all the documents identified in the evidence. 


### ATPR 

##STANFORD_HOME
You must add STANFORD_HOME variable to the path. STANFORD_HOME is the dir where you have the Stanford libraries for NLP. 

[![stanford_home.png](https://s12.postimg.org/uivuqcbod/stanford_home.png)](https://postimg.org/image/abiey1e6x/)