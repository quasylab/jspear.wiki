The module **ds** contains classes and interfaces allowing for modelling the current status of the application relevant data, the updates on those data, and the functions and the expressions over them. In particular:

* Class **DataState** models _data states_, where a data state consists in the _current value_ of the application relevant _data_.
* Record **DataRange** models _value ranges_, where a value range consists in the _range of values_ that can be taken by a datum.
* Class **DataStateUpdate** models _updates_ to data states, where an update consists in the assignment of a new value to a datum.
* Enum **RelationOperator** models classical _ordering relations_ over reals.
* Interface **DataStateFunction** specifies _random functions_ from data states to data states.
* Interface **DataStateExpression** specifies _expressions_ over data states.
* Interface **DataStateRandomExpression** specifies _random expressions_ over data states.

### Class **DataState**: details.

Variable **data** is an array hosting the values of the data. 

Variable **dataRange** is an array hosting the data ranges of the data.

Constructors exploit method **apply** of **DataRange** to ensure that the value of all data fall in the admitted ranges. 

Method **apply** returns a new data state obtained by applying a list of updates to the current data state.

Method **set** allows for assigning a new value to a given datum.

Method **get** allows for reading the value of a given datum.


### Record **DataRange** in detail. 

### Class **DataStateUpdate** in detail. 

### Interface **DataStateFunction** in detail. 

### Interface **DataStateFunction** in detail.  

### Interface **DataStateRandomExpression** in detail. 

