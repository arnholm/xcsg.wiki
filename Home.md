# xcsg wiki #

`xcsg` is an XML file protocol (file extension .xcsg) and an application for creating 3d solid models based on [Constructive Solid Geometry](https://en.wikipedia.org/wiki/Constructive_solid_geometry) (CSG). The file protocol provides a way to define primitives, transformations and operators for 2d and 3d objects. The application processes this information, creating a 3d solid model.

## The xcsg file protocol ##

An XCSG file contains a single root tag `<xcsg>`. All direct or indirect children of this root tag shall follow strictly the definitions given here. The `<xcsg>` tag has a version attribute identifying the xcsg protocol version and  the optional global [secant tolerance](secant_tolerance) attribute. If the optional `<metadata>` child tag is present, it shall contain a `<software>`subtag to define which software name/version created the file, and `<model>` subtag twith model name and [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatted model creation time [UTC].

```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0" secant_tolerance="0.01">
    <metadata>
        <software name="angelcad" version="V3.3-02"/>
        <model name="MyModelName" created="2017-05-01T10:35:37"/>
    </metadata>
    .... contents ...
</xcsg>
```
The file contents are 2d and 3d primitives and operators as shown below. 3d objects and operators define 3d objects directly, while 2d objects exist in the xy-plane and are typically "extruded" to create 3d objects. The top level defines exactly one model object. The primitives and operators may be subject to [Transformations](transformations). The level of discretization is controlled using the global [Secant tolerance](secant_tolerance).


primitives (2d) | operators (2d) | primitives (3d) | operators (3d)
------------ | ------------- | ------------ | -------------
[circle](circle.md)         | [union2d](union2d.md)              | [cone](cone.md)             | [union3d](union3d.md) 
[square](square.md)         | [difference2d](difference2d.md)    | [cube](cube.md)             | [difference3d](difference3d.md) 
[polygon](polygon.md)       | [intersection2d](intersection2d.md)| [cuboid](cuboid.md)         | [intersection3d](intersection3d.md) 
[rectangle](rectangle.md)   | [fill2d](fill2d.md)                | [cylinder](cylinder.md)     | [hull3d](hull3d.md) 
 .                          | [hull2d](hull2d.md)                | [polyhedron](polyhedron.md) | [linear_extrude](linear_extrude.md)  
 .                          | [offset2d](offset2d.md)            | [sphere](sphere.md)         | [rotate_extrude](rotate_extrude.md) 
 .                          | [minkowski2d](minkowski2d.md)      |                           . | [transform_extrude](transform_extrude.md) 
 .                          |                                  . |                           . | [sweep](sweep.md) 
 .                          |                                  . |                           . | [minkowski3d](minkowski3d.md) 

