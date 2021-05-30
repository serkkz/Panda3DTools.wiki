## Setting

After installing the plugin, you need to configure it.

There are three export modes.

### Scene

Active when there is no selected object.

![Image alt](https://github.com/serkkz/res/blob/master/interface_settings_scene.png)

Specify the project directory, that is, the root folder of the game. Also set the relative catalog.

For example:

Directory project: **D:\mygame**

Relative catalog: **Scene**

File name: **Scene**

Creates such a path.

```
mygame
  Scene
    Scene.bam
```
Objects that are not supported will be ignored when exporting.

### Object

Active when there is selected object.

![Image alt](https://github.com/serkkz/res/blob/master/interface_settings_object.png)

Specify the project directory, that is, the root folder of the game. Also set the relative catalog.

For example:

Directory project: **D:\mygame**

Relative catalog: **Object**

File name: **Plane**

Creates such a path.

```
mygame
  Object
    Plane.bam
```

### Select

Active if more than one is selected. For example, a **Сube** and a **Plane**.

![Image alt](https://github.com/serkkz/res/blob/master/interface_settings_groop.png)

Specify the project directory, that is, the root folder of the game. Also set the relative catalog.

For example:

Directory project: **D:\mygame**

Relative catalog: **Object**

File name: 

Creates such a path.

```
mygame
  Other
    Plane.bam
    Cube.bam
```

For example:

Directory project: **D:\mygame**

Relative catalog: **Object**

File name: **Group**

Creates such a path.

```
mygame
  Other
    Group.bam
      Cube
      Plane
```

The objects will be merged into a single file.