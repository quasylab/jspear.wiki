The module **ds** contains classes and interfaces allowing for modelling the current status of the application relevant data, the updates on those data, and the functions and the expressions over them. In particular:

* Class [**DataState**](https://github.com/quasylab/jspear/wiki/CLass-Data-State/) models _data states_, where a data state consists in the _current value_ of the application relevant _data_.
* Record **DataRange** models _value ranges_, where a value range consists in the _range of values_ that can be taken by a datum.
* Class **DataStateUpdate** models _updates_ to data states, where an update consists in the assignment of a new value to a datum.
* Enum **RelationOperator** models classical _ordering relations_ over reals.
* Interface **DataStateFunction** specifies _random functions_ from data states to data states.
* Interface **DataStateExpression** specifies _expressions_ over data states.
* Interface **DataStateRandomExpression** specifies _random expressions_ over data states.

### Class DataState.

This class has two private instance variables: 
* **data**, which is an array hosting the values of the data. 
* **dataRange**, which is an array hosting the data ranges of the data.

All constructors exploit method **apply** of **DataRange** to ensure that the value of all data fall in the admitted ranges. 

The class offers the following public methods:

* **apply**, which returns a new data state obtained by applying a list of updates given as argument to the current data state.
* **set**, which allows for assigning a new value to a given datum.
* **get**, which allows for reading the value of a given datum.
* **size**, which returns the number of data in the data states.

The class offers several public static methods (**greaterThan**, **greaterOrEqualThan**, **lessThan**, **lessOrEqualThan**, and **equalsTo**), which return predicates over data states allowing for comparing an argument datum with an argument value. 



### Record **DataRange**.
This record has two instance variable:
* **minValue**, which is the minimal admitted value.
* **maxValue**, which is the maximal admitted value.
 
The record offers public instance method **apply**, which forces the argument value to be in the admitted interval of values.

The record offers public static method **apply**, which applies instance method **apply** to all elements of an argument array of values and an arguments array of data ranges.


### Class **DataStateUpdate**.
This class has two private instance variables: 
* **index**, which identifies the datum to be updated. 
* **value**, which is the value to be assigned to that datum.

Besides constructors and get methods, the class offers the static method **set**, which returns a random function mapping a data state to a list of updates consisting of a single update, built with the argument index and the argument value. 
 

### Interface **DataStateFunction**.
This interface has two methods:
* **apply**, which applies the function to an argument random generator and an argument data state.
* **compose**, which returns the function obtained by composing the argument function with the current one.


### Interface **DataStateExpression**.
This functional interface extends the functional interface **ToDoubleFunction<DataState>**.

The interface has a method **eval**, which evaluates the expression on the argument data state, and overrides method applyAsDouble by calling method **eval**. 

Then, it offers two default methods:
* **apply**, which returns a composed expression that applies the argument unary operator to the value obtained by evaluating this expression.
* **apply**, which returns a composed expression that applies the argument binary operator to the values obtained by evaluating this expression and the argument expression.



### Interface **DataStateRandomExpression**.
This functional interface is similar to interface **DataStateExpression**, but method **eval** requires a random generator besides a data state.
