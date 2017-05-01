# polyhedron  

A polyhedron defines a surface mesh consisting of vertices with 3d coordinates and flat faces defined using vertex indices.  

* A face may refer to N vertices, but the face must be flat, i.e. the vertices referenced from a face must all lie in the same plane. 

* The implicit face normal __must point away from the polyhedron material__.  Notice that this must always be true, also for faces in any internal cavities. The face normal must never point into the body material. For a triangular face, the face normal can be computed as the cross product between the first and second edge. However, for a general polygon face (potentially concave) this will not be sufficient, a more elaborate procedure such as e.g. [Newell's method](http://www.sciencedirect.com/science/article/pii/B978008050755250052X) is then required to reliably establish the face normal.

* The vertices listed are implicitly numbered [0,N-1], where N is number of vertices in the polyhedron.

Complete polyhedron example, pyramid with square base:
```xml
<?xml version="1.0" encoding="utf-8"?>
<xcsg version="1.0">
    <polyhedron>
        <vertices>
            <vertex x="-10" y="-10" z="-10"/>
            <vertex x="10" y="-10" z="-10"/>
            <vertex x="10" y="10" z="-10"/>
            <vertex x="-10" y="10" z="-10"/>
            <vertex x="0" y="0" z="10"/>
        </vertices>
        <faces>
            <face>
                <fv index="3"/>
                <fv index="2"/>
                <fv index="1"/>
                <fv index="0"/>
            </face>
            <face>
                <fv index="0"/>
                <fv index="1"/>
                <fv index="4"/>
            </face>
            <face>
                <fv index="1"/>
                <fv index="2"/>
                <fv index="4"/>
            </face>
            <face>
                <fv index="2"/>
                <fv index="3"/>
                <fv index="4"/>
            </face>
            <face>
                <fv index="3"/>
                <fv index="0"/>
                <fv index="4"/>
            </face>
        </faces>
    </polyhedron>
</xcsg>
```

![](images/polyhedron.png)


