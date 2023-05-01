# Structureof the Code
## General Information
The project consists of the following 6 files.

`CityGML2OBJs.py`

`polygon3dmodule.py`

`markup3dmodule.py`

`CityGMLTranslation.py`

`generateMTL.py`

`plotcolorbar.py`

## CityGML2OBJs.py

This is the main file of the functionality. It contains the main function and the following functionalities:

* Evaluation of the Command Line Arguments / Environment Parameters (input- / output-directory, optional parameters)



* Iterarting over and reading all the files in the input directory. The following file extensions are supported: `*.gml`, `*.GML`, `*.xml`, `*.XML`
* Definition of the Namespaces. There are different definitions for `CityGML 1.0` and `CityGML 2.0`. The version of the CityGML file is identified by the analysis of the root tag.
* Iteration within the CityGML file. Detailed information about the iteration can be found here.

