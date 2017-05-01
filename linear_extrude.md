# linear_extrude  

The operator `<linear_extrude>` “extrudes” a set of 2d shapes in z-direction into a solid.  No solid may occur in the set of input shapes.


Parameter name | Description | Status
-------------- | ------------ | ---------
dz | Extrusion extent in z-direction | required

Using linear_extrude on the result of a 2d difference
```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0">
    <linear_extrude dz="10">
        <difference2d>
            <square size="40" center="true"/>
            <circle r="17"/>
        </difference2d>
    </linear_extrude>
</xcsg>
```

![](images/linear_extrude.png)

