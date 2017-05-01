# intersection2d  


The boolean operator `<intersection2d>` specifies the intersection of a set of 2d shapes contained. The result is a new 2d shape. 

Example with the 2d intersection of a circle and an offset square extruded to create a 3d solid.
```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0">
    <linear_extrude dz="1">
        <intersection2d>
            <square size="11" center="false"/>
            <circle r="5">
                <tmatrix>
                    <trow c0="1" c1="0" c2="0" c3="8"/>
                    <trow c0="0" c1="1" c2="0" c3="8"/>
                    <trow c0="0" c1="0" c2="1" c3="0"/>
                    <trow c0="0" c1="0" c2="0" c3="1"/>
                </tmatrix>
            </circle>
        </intersection2d>
    </linear_extrude>
</xcsg>
```

![](images/intersection2d.png)

