Module **Controller** contains all classes and interfaces that allows for modelling _controllers_. In particular:
* Interface **Controller** specifies controllers.
* Class **ControllerRegistry** allows for creating a registry of controllers.
* Record **EffectStep** models the _effects_ of a computation step performed by a controller, where an effect consists in a _set of updates_ on data state and the selection of the _new controller_ that will run at next step.
* Class **NilController** implements a controller that does not perform any action, namely at each computation steps it produces an empty set of updates.
* Class **ActionController** implements a controller consisting of an action, which reads the data state and produces a list of updates that are applied on that data state in the present computation step, and a controller that will run at next step.  
* Class **AssignmentController** implements a controller consisting of a sequence of assignments, that have to be immediately applied to the data state, and a controller that runs on the obtained data state. 
* Class **ExecController** implements a controller consisting of a controller that starts running at present computation step.
* Class **StepController** implements a controller consisting of a countdown and a controller that will run after a number of steps determined by the countdown.
* Class **IfThenElseController** implements a controller consisting in a guard and two controllers, the idea being that by evaluating the guard on the data state one of those two controllers is selected. 
* Class **ParallelController** implements a controller consisting in two controllers that run synchronously in parallel. 


Functional interface **Controller** 
 


Class **ControllerRegistry** 

 Record **EffectStep**

 Class **NilController**

 Class **ActionController**

 Class **AssignmentController**

 Class **ExecController**

 Class **StepController**

 Class **IfThenElseController**

 Class **ParallelController**
