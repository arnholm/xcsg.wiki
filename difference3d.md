# difference3d  

The boolean operator `<difference3d>` specifies the difference between the first 2d shape contained and the subsequent ones. The result is a new solid. 

Example with the 3d difference of a sphere subtracted from a centered cube.
```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0">
    <difference3d>
        <cube size="50" center="true"/>
        <sphere r="33"/>
    </difference3d>
</xcsg>
```

![](images/difference3d.png)

