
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








This class has a private final variable **controllers** that realises the registry as a map from **String** to **Controller**.
The class offers classical **set** and **get** methods allowing for adding a new element to the register or to recover a controller starting from its name.

