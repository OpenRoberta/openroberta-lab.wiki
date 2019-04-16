The OpenRoberta software consists of a server component, sub modules for [robot plugins](https://github.com/OpenRoberta/robertalab/wiki/Plugin-Structure-for-Robots) and the web frontend.

# Server
The server side components are written in Java and located in the source tree under [OpenRobertaParent/OpenRobertaServer/src](https://github.com/OpenRoberta/robertalab/tree/develop/OpenRobertaParent/OpenRobertaServer/src).

Persistence is implemented using the [hibernate orm](http://hibernate.org/orm/) and related classes are defined under [OpenRobertaParent/OpenRobertaServer/src/main/java/de/fhg/iais/roberta/persistence](https://github.com/OpenRoberta/robertalab/tree/develop/OpenRobertaParent/OpenRobertaServer/src/main/java/de/fhg/iais/roberta/persistence). The entities are found in the `bo` (business objects) sub-directory and are pojos (plain old java objects). The `dao` (data access object) sub-directory contains classes that implement loading and storing entities. The database layout is defined in [OpenRobertaParent/OpenRobertaServer/src/main/resources/create-tables.sql](https://github.com/OpenRoberta/robertalab/blob/master/OpenRobertaParent/OpenRobertaServer/src/main/resources/create-tables.sql)

The robot functionality is contained in plugins. The robots that are offered by a server are configured through the `robot.whitelist` property.

_TODO_:
* main server components
* list of server properties, see [RobertaProperties](https://github.com/OpenRoberta/robertalab/blob/HEAD/OpenRobertaParent/OpenRobertaRobot/src/main/java/de/fhg/iais/roberta/util/RobertaProperties.java)
* robot plugins

# Web Frontend
The web frontend is written in JavaScript and located in the source tree under [OpenRobertaParent/OpenRobertaServer/staticResources](https://github.com/OpenRoberta/robertalab/tree/develop/OpenRobertaParent/OpenRobertaServer/staticResources).

_TODO_:
* simulation
* mvc style
