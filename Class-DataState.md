This class implementing data states has two private instance variables: 

* **data**, which is an array hosting the values of the data. 

* **dataRange**, which is an array hosting the value ranges of the data.

All constructors exploit method **apply** of [DataRange](https://github.com/quasylab/jspear/wiki/Record-Data-Range) to ensure that the value of all data fall in the admitted ranges. 

The class offers the following public methods:

* **apply**, which returns a new data state obtained by applying a given list of updates (i.e. a list of [DataStateUpdate](https://github.com/quasylab/jspear/wiki/Class-Data-State-Update)) to the current data state.
* **set**, which allows for assigning a new value to a given datum.
* **get**, which allows for reading the value of a given datum.
* **size**, which returns the cardinality of data in the data state.

The class offers several public static methods (**greaterThan**, **greaterOrEqualThan**, **lessThan**, **lessOrEqualThan**, and **equalsTo**), which return predicates over data states allowing for comparing an argument datum with an argument value. 


