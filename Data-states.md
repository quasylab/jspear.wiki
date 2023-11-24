The module **ds** contains classes and interfaces allowing for modelling the _current status_ of the application relevant data, the _updates_ on those data, and the _functions_ and the _expressions_ over them. 

A data state is used as a component of a [system configuration](https://github.com/quasylab/jspear/wiki/Systems/).

The module contains the following classes and interfaces.

* Class [DataState](https://github.com/quasylab/jspear/wiki/CLass-DataState/) models _data states_, where a data state consists in the _current value_ and the admissible range of values of data. 

* Record [DataRange](https://github.com/quasylab/jspear/wiki/Record-DataRange/) models _value ranges_, where a value range consists in the _range of values_ that can be assumed by a datum.

* Class [DataStateUpdate](https://github.com/quasylab/jspear/wiki/Data-State-Update/) models _updates_ on data states, where an update consists in the assignment of a new value to a datum.

* Enum [RelationOperator](https://github.com/quasylab/jspear/wiki/Relation-Operator/) models classical _ordering relations_ over reals.

* Interface [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State-Function/) specifies _random functions_ from data states to data states.

* Interface [DataStateExpression](https://github.com/quasylab/jspear/wiki/Data-State_Expression/) specifies _expressions_ over data states.

* Interface [DataStateRandomExpression](https://github.com/quasylab/jspear/wiki/Data-State-Random-Expression/) specifies _random expressions_ over data states.




