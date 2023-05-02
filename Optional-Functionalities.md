This page gives detailed information about the different optional parameters that can be invoked.
## Semantics option
This option is going to create an individual OBJ file for each of the boundary surfaces (e.g. `RoofSurface` `WallSurface` `GroundSurface`)

## Geometry validation
This option can be used in order to validate the geometries and skip invalid ones. invalid geometries are reported with their respective `<gml:id>`

## Object preservation
The name of the object will be derived from the <gml:id>, if not, an ordered list will be made starting from 1, and each object will be named as an integer from 1 to n, where n is the number of objects

## Skipping the triangulation

OBJ supports polygons, but most software packages prefer triangles. Hence the polygons are triangulated by default (another reason is that OBJ doesn't support polys with holes). However, this may cause problems in some instances, or you might prefer to preserve polygons. Sometimes it also helps to bypass invalid geometries in CityGML data sets.

## Conversion of the resulting dataset into a local CRS

Normally CityGML data sets are geo-referenced. This may be a problem for some software packages. This option can be used in order to convert the data set to a local system. The origin of the local system correspond to the point with the smallest coordinates (usually the one closest to south-west). this conversion takes place after theprocessing and only affects the vertices in the OBJ file.

## CitGML translation before processing
If this functionality is invoked, the CityGML datasets in the input folder are translated into a local coordinate system before any further processing. The implementation of this function is motivated by numerical instabilities of the conversion functionality. For some datasets (e.g the [FZK House](https://www.citygmlwiki.org/index.php?title=FZK_Haus)) numerical instabilities can cause errors due to the high absoulte coordinate values. The idea of this translation function is to reduce the absolute value of the coordinates by performing a translation into a local coordinate system. the following graphic gives an example on the effect of using this optional functionality.

![Better_Window](https://user-images.githubusercontent.com/44395224/235750325-041b6144-0a08-46b0-8e9d-f0566aa6f501.png)

The image on the left side displays the circular window without translation into a local CRS. the image in the right side shows, how the translation into a local CRS has improved the result.

The concept of the implementation is summarized in the following diagram: 

![Translation_Workflow drawio](https://user-images.githubusercontent.com/44395224/235760922-107ba3cf-ffd8-420b-a347-3aa5450e20a5.svg)
