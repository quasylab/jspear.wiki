This class implementing a registry of controllers (i.e. [Controller](https://github.com/quasylab/jspear/wiki/Controller-Registry/Interface-Controller) has a private final variable **controllers** that realises the registry as a map from strings to controllers, where strings are intended to be the names of the controllers.

Method **get** return the controller in the registry having a given name. If no controller in the registry has that name, then a NoneController ([NoneController](https://github.com/quasylab/jspear/wiki/Controller-Registry/Class-NoneController)) is returned.

Method **set** adds to the registry a new pair (name, controller).

Method **reference**
