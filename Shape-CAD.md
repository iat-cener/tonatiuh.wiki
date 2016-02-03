There is the possibility to import surface geometries form CAD file. Currently, STL files format (ASCII or binary) are allowed. The following procedure shows how import surfaces using Tonatiuh:

1. Select a surface node.
2. Select _ShapeCAD_ form the Shape menu or from the Shape taskbar.
<table>
<tr>
<td align='center'>
[[https://github.com/iat-cener/tonatiuh/blob/master/images/userguide/InsertShapeCAD.png]]
</td>
</tr>
<tr>
<td align='center'>
<b>Figure 1.</b> Insert CAD surface.</td>
</tr>
</table>

3. When the action to insert this shape is selected by the user, a dialog window is opened to enable the selection of the desired CAD file geometry. Select the file and click Open:
<table>
<tr>
<td align='center'>
[[https://github.com/iat-cener/tonatiuh/blob/master/images/userguide/SelectCADFile.png]]
</td>
</tr>
<tr>
<td align='center'>
<b>Figure 2.</b> Select a STL CAD file.</td>
</tr>
</table>
 
4. After the file selection, the new shape will be shown in Tonatiuh main windows.
 <table>
<tr>
<td align='center'>
[[https://github.com/iat-cener/tonatiuh/blob/master/images/userguide/SelectCADFile.png]]
</td>
</tr>
<tr>
<td align='center'>
<b>Figure 3.</b> Tonatiuh main window view after importing a shape from CAD file.</td>
</tr>
</table>

The users have also an alternative way to insert these geometries in Tonatiuh, using the scripting. The following code is an example of scripting to create a cube importing the geometry from STL file:

``` javascript
tonatiuh.New();
tonatiuh.SelectNode( "//SunNode/RootNode" );
tonatiuh.CreateSurfaceNode();
tonatiuh.SelectNode( "//SunNode/RootNode/TShapeKit1" );
var arg = new Array("C:/Cube.stl" );
tonatiuh.CreateShape( "CAD_Shape", 1, arg );
```

***
[[Type of Nodes|Node types description]] | [[User's Guide]] | [[Wiki Home|Home]]


 


