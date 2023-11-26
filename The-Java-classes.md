Let us now explore the back-end of STARK.

It consists of six modules:

* The module [ds](https://github.com/quasylab/jspear/wiki/Data-States) contains all classes and interfaces allowing for modelling _data states_, the _updates_ on data states, and the _functions_ and the _expressions_ over them, where a data status is the _current status_ of the application relevant data

* The module [controller](https://github.com/quasylab/jspear/wiki/Controllers) contains all classes and interfaces that allows for modelling _controllers_, where a controller is a program that, at each time instant, is able to read the date statue and to produce an effect, which consists in two entities: a list of updates on data state and the choice of the controller that will work at next instant of time.

* The module [distance](https://github.com/quasylab/jspear/wiki/Distance-expressions) contains all classes and interfaces that allows for modelling _distance expressions_, where a distance expression allows for quantifying the differences between the evolution of two systems.


* The module [perturbation](https://github.com/quasylab/jspear/wiki/Perturbations) contains all classes and interfaces that allows for modelling _perturbations_, where a perturbation affects the behaviour of systems by corrupting their data state at proper computation steps.