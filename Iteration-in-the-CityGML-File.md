The following Diagram gives an Overview on the general concept of the iterations that are used in the functionality. The following diagram only applies for the standard settings without the incorporation of any optional parameters:

<br></br>
![Ablauf_Iteration drawio](https://user-images.githubusercontent.com/44395224/235438699-759f65a3-1ad5-4ada-9f2f-d41bcdd8ab68.png)


* Iteration over all the Files in the input directory. This iteration takes place in the `CityGML2OBJs.py` - file. The following file extensions are supported: `*.gml`, `*.GML`, `*.xml`, `*.XML`

* Iteration over  all the `CityObjectMember`. This iteration takes place in the `CityGML2OBJs.py` - file.

* Iteration over all the `Building` -objects and over all the other objects, separately. The following other object types are supported: `Road`
`PlantCover` 
`GenericCityObject` 
`CityFurniture` 
`Relief`
`Tunnel` 
`WaterBody` 
`Bridge` 
. This iteration takes place in the `CityGML2OBJs.py` - file.

* Iteration over all the polygons. The polygons of an object are found by the application of the `markup3dmodule.polygonFinder(...)` `in the markup3dmodule.py` - file.  The iteration over the resulting set of polygons takes place in the `CityGML2OBJs.py` - file.