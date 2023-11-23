The module **ds** contains classes and interfaces allowing for modelling the current status of the application relevant data, the updates on those data, and the functions and the expressions over them. In particular:

* Class [DataState](https://github.com/quasylab/jspear/wiki/CLass-DataState/) models _data states_, where a data state consists in the _current value_ of the application relevant _data_.
* Record [DataRange](https://github.com/quasylab/jspear/wiki/Record-DataRange/) models _value ranges_, where a value range consists in the _range of values_ that can be taken by a datum.
* Class **DataStateUpdate** models _updates_ to data states, where an update consists in the assignment of a new value to a datum.
* Enum **RelationOperator** models classical _ordering relations_ over reals.
* Interface **DataStateFunction** specifies _random functions_ from data states to data states.
* Interface **DataStateExpression** specifies _expressions_ over data states.
* Interface **DataStateRandomExpression** specifies _random expressions_ over data states.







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
