## Welcome to Python OpenStreetMap wiki!

*Python OpenStreetMap* is an application to select roads from a map in order to make a traffic simulation with them in the simulator *SUMO*. It works with *Overpass API* and its language *Overpass QL*, which can be written manually. However, POSM is created for users who don't know anything about it. What they have to know is how the roads are stored in *OpenStreetMap*.

## Components of the application

As we can see in the next picture there are four main components in the application. In the area delimited by the yellow rectangle there is a map where we can see the roads selected by our configuration. This configuration is made in the red area, in the toolbox or interactive mode. That configuration is translated to *Overpass QL*, that is shown in the blue area. Finally, the orange area contains the console, where we will be notified of the progress of our executions and the errors that may occur.

[[images/parts.png]]