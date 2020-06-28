OpenStreetMap (OSM) is a project that creates and distributes free geographic data from around the world. _Python Open Street Map_ is able to filter data from _OSM_ maps. There are three types of [elements](https://wiki.openstreetmap.org/wiki/Elements#Way) in those maps:

- **Nodes**: points in space located with coordinates.
- **Ways**: sorted list of nodes connected.
- **Relation**: establishes a relationship between other elements.

However the UI also includes [areas](https://wiki.openstreetmap.org/wiki/Area) that are closed ways. They are mainly used to select the elements inside them but the UI doesn't take advantage of these features so far. 

Each element has several properties that explain what it is representing. Each property is composed of a *name* and the *value*. For example, there is a property called *maxspeed* and some of its values are **120** or **60**. We can see it can give some important information that we can use to select roads.

In case you need more information you can access their [wiki](https://wiki.openstreetmap.org/wiki/Main_Page).
