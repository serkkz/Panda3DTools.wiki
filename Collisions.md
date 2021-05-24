The plugin supports the export of collisions. Currently, it is possible to export 'CollisionPolygon'.

However, there are a number of nuances that should be taken into account. It is preferable to use polygons with four sides, of course, they must be coplanar.

Otherwise, polygons with more than four sides will be divided into triangles. If the polygons are not coplanar, they will also be divided into a triangles.

It is not easy to turn a ready-made grid into coplanar triangles, so you should initially create them from scratch. Using the Bisect tools and the F2 addon to create coplanar polygons.

To check the number of sides and the coplanarity of polygons, the tools are built into the exporter.


