The plugin supports the export of collisions. Currently, it is possible to export `CollisionPolygon`.

However, there are a number of nuances that should be taken into account. It is preferable to use polygons with four sides, of course, they must be coplanar. Otherwise, polygons with more than four sides will be divided into triangles. If the polygons are not coplanar, they will also be divided into a triangles.

It is not easy to turn a ready-made grid into coplanar triangles, so you should initially create them from scratch. To check the number of sides and the coplanarity of polygons, the tools are built into the exporter.

![Image alt](https://github.com/serkkz/res/blob/master/interface_collides.png)

You can skip the step of bringing polygons to coplanarity, of course, and ignore the use of polygons with only four sides. However, as I said above, this will be converted to triangles. This means that the collision check time will be longer. 

In the case of a single plane, which is coplanar and non-coplanar, the time will differ exactly twice.