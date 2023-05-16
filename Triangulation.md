
An important concept in the framework of this application is the triangulation. It is used in order to represent the polygons within a `CityGML` file by sets of triangles.

## Capabilities

<ul>
<li>
Support of non-convex polygons
</li>
<li>
Support of polygons with holes
</li>
<li>
Limited support of polygons with non-convex holes
</li>
</ul>

## Methodology

The [Triangle Library](https://rufat.be/triangle/) is used in this project. 
<ul>
<li>
This triangulation only works in 2D. Therefore, a projection of the polygons is performed. The correct projection direction is determined by the examination of the respective surface normals with a tolerance of 10e-2.
</li>
<li>
For the triangulation of polygons with holes, a point that is contained in the hole is required. With standard settings, this point will be the centroid of the respective hole. This can cause problems with the triangulation of polygons with non-convex holes. For such polygons, the centroid might be located outside of the respective hole.
</li>
<li>
The triangulation is important to represent non-convex polygons. The triangulation can be skipped . While this can be useful in the presence of polygons that corrupt the triangulation, correct representation of non-convex polygons will be lost.
</li>
<li>
The triangulation makes use of the Numpy float datatype
</li>
<li>
The triangulation function uses an optional parameter in order to triangulate a planar straight line graph.
</li>
</ul>


