# rectangle  


A rectangle is defined by its extents in x and y.  It extends from the origin in x and y directons, unless the “center” option is specified, in which case the geometric centre of the rectangle will coincide with the origin.


Parameter name | Description | Status
-------------- | ------------ | ---------
dx | Extent in x | required
dy | Extent in y | required
center | center on origin (true/false) | optional (default=false)


XML syntax for basic rectangle primitive (2d) 
```xml
<rectangle dx="20" dy="10" center="false"/>
```


Complete example with a rectangle extruded to create a 3d solid
```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0">
    <linear_extrude dz="1">
        <rectangle dx="20" dy="10" center="false"/>
    </linear_extrude>
</xcsg>
```

Rectangle with `center="false"`
![](images/rectangle.png)

Rectangle with `center="true"`
![](images/rectangle_center.png)

