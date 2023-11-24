
Module **Controller** contains all classes and interfaces that allows for modelling _controllers_. 

In detail, the module has the following classes and interfaces:

* Interface [Controller](https://github.com/quasylab/jspear/wiki/Controller/) specifies controllers. 
Controllers are constructed in a compositional way by using suitable operators, and there is a class implementing the interface for each of those operators.

* Class [ControllerRegistry](https://github.com/quasylab/jspear/wiki/Controller-Registry/) allows for creating a registry of controllers.

* Record [EffectStep](https://github.com/quasylab/jspear/wiki/Effect-Step/) models the _effects_ of a computation step performed by a controller, where an effect consists in a _list of updates_ that must be applied on data state and the _new controller_ that will run at next step. Effects are computed inductively with respect to the structure of the controller and depend on the current data state.

* Class [NilController](https://github.com/quasylab/jspear/wiki/Nil-Controller/) implements a controller that does not perform any action at any computation step, namely a controller that produces an empty list of updates at each computation step.

* Class [ActionController](https://github.com/quasylab/jspear/wiki/Action-Controller/) implements a controller consisting of both an action, which reads the data state and produces a list of updates that are applied on that data state in the present computation step, and a controller, which will run at next step.  

* Class [AssignmentController](https://github.com/quasylab/jspear/wiki/Assignment-Controller/) implements a controller consisting of a list of assignments, that have to be immediately applied to the data state, and a controller that runs at the present computation step on the obtained data state. 

* Class [ExecController](https://github.com/quasylab/jspear/wiki/Exec-Controller/) implements a controller consisting of a controller that starts running at present computation step.

* Class [StepController](https://github.com/quasylab/jspear/wiki/Step-Controller/) implements a controller consisting of a countdown and a controller that will run after a number of steps determined by the countdown.

* Class [IfThenElseController](https://github.com/quasylab/jspear/wiki/If-Then-Else-Controller/) implements a controller consisting in a guard and two controllers, the idea being that by evaluating the guard on the data state, one of those two controllers is selected. 

* Class [GenerativeChoiceController](https://github.com/quasylab/jspear/wiki/Generative-Choice-Controller/) implements a controller consisting in a probability weight and two controllers, the idea being that one of those two controllers is probabilistic selected.

* Class [ParallelController](https://github.com/quasylab/jspear/wiki/Parallel-Controller/) implements a controller consisting in two controllers that run synchronously in parallel. 

* Class [ProbabilisticInterleavingController](https://github.com/quasylab/jspear/wiki/Probabilistic-Interleaving-Controller/) implements a controller consisting in two controllers that run in probabilistic interleaving. 


### Interface **Controller**.
This functional interface has a method **next**, specifying a mapping from a random generator and a data state to an effect.
Actually, this method specifies the task that a controller has to do in a single computation step: reading the data state for deriving both the list of updates to be applied on that data state and the controller that will run at next step.
The classes implementing the interface will define this method inductively with respect to the structure of controller.

### Record EffectStep<T> 
This record has two variables:
* **effect**, which is the list of updates that are applied on the data state at present computation step.
* **next**, which is the new controller that will run at next computation step.  
 
This record offers the following public methods:
* **isCompleted**, which returns if the controller of this effect is not null.
* **apply**, which returns a new effect obtained from this by applying on the controller an unary operator given as parameter.
* **parallel**, which returns a new effect obtained as the parallel application of this effect and the effect given as parameter.
* **applyBefore**, which returns a new effect obtained from this by concatenating the updates with a list of updates given as parameter.
* **applyAfter**, which returns this effect, if it has a controller, or an effect given as parameter and modified by concatenating to its updates the updates of this, otherwise.



### Class **ControllerRegistry** 

This class has a private final variable **controllers** that realises the registry as a map from **String** to **Controller**.
The class offers classical **set** and **get** methods allowing for adding a new element to the register or to recover a controller starting from its name.

### Class **NilController**
Method **next** simply returns the empty list of updates and this as a new controller.

### Class **ActionController**
This class implements **Controller**. The class has two private final instance variables:
* **action**, which is a random function mapping a data state to a list of updates.
* **controller**, which is the controller that will run at next step.

Method **next** returns an effect consisting of the list of updates obtained by applying **action** on the current data state, and **controller**.

### Class **AssignmentController**
This class implements **Controller**. The class has two private final instance variables:
* **assignments**, which is a list of updates.
* **controller**, which is the controller.

Method **next** returns the effect of **controller** with the updates concatenated with those in **assignment**. 
Technically, method **applyBefore** of class **EffectStep** is exploited to obtain such a concatenation.


### Class **ExecController** 
This class implements **Controller**. The class has a private final instance variable **nextController**, which is the controller that starts immediately.

Method **next** simply calls method **next** of **nextController**.

### Class **StepController**

This class implements **Controller**. The class has two private final instance variables:
* **steps**, which implements the countdown as a random function from data states to integers.
* **nextController**, which is the controller that starts when the countdown is zero.

Method **next** first applies function **step** to the data state. 
If the result is positive, then the method returns an effect consisting of the empty list of updates and a new **StepController** that differs from this since the function **step** returns the same result returned by function **step** of this minus one.
Otherwise, the method returns the effect consisting of the empty list of updates and **nextController**.


### Class **IfThenElseController**

This class implements **Controller**. The class has three private final instance variables:
* **guard**, which is a random predicate that is applied to the data state.
* **thenController**, which is the controller that runs if **guard** evaluates to true.
* **elseController**, which is the controller that runs if **guard** evaluates to false.

Method **next** evaluates **guard** and calls either method **next** of **thenController**, if **guard** returns true, or method **next** of **elseController**, otherwise.

### Class **GenerativeChoiceController**

This class implements **Controller**. The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is the controllers that runs with probability **p**.
* **rightController**, which is the controllers that runs with probability **1-p**.

Method **next** generates a random number.
If this number is less than **p**, then the method **next** of **leftController** is called, otherwise the method **next** of **rightController** is called.


### Class **ParallelController**

This class implements **Controller**. The class has two private final instance variables:
* **leftController**, which is one of the two controllers running in parallel.
* **rightController**, which is the other controller running in parallel.

Method **next** returns the effect obtained by the parallel application of the effects obtained by applying **next** to **leftController** and to **rightController**. This parallel application of effects is obtained by exploiting method **parallel** of **EffectStep**.


### Class **ProbabilisticInterleavingController**

This class implements **Controller**. The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is one of the two controllers running in interleaving.
* **rightController**, which is the other controller running in interleaving.

Method **next** generates a random number.
If this number is less than **p**, then **leftController** moves, otherwise **rightController** moves.
In the former case, the method obtains an effect by calling the method **next** of **leftController** and returns it after having composed its new controller in probabilistic interleaving with **rightController**.
In the latter case, the method obtains an effect by calling the method **next** of **rightController** and returns it after having composed its new controller in probabilistic interleaving with **leftController**.




