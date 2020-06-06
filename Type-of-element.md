_OpenStreetMap_ has three types of [elements](https://wiki.openstreetmap.org/wiki/Elements#Way) on its database:
-
* Nodes: points in space located with coordinates.
* Ways: point's connection with a common meaning.
* Relation: establishes a relationship between other elements.

However the UI also includes [areas](https://wiki.openstreetmap.org/wiki/Area) that are closed ways. They are mainly used to select the elements inside them but the UI doesn't take advantage of these features so far. It is possible to select more than one type at once but the area can't be combined with the others.