
***
Let us now explore the back-end of STARK.

There are several classes and interface allowing for modelling systems and their evolutions:

* Interface [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) specifies system configurations. 

* Class [ControlledSystem](https://github.com/quasylab/jspear/wiki/Class-ControlledSystems) models system configurations consisting of a a _data state_ (i.e., a [DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)), a _controller_ (i.e., a [Controller](https://github.com/quasylab/jspear/wiki/Interface-Controller)), and an _environment_ (i.e., a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Interface-Data-State-Function)).

* Class [PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystems) models system configurations (i.e., [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)) affected by a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

* Class [SampleSet\<T extends SystemState\>](https://github.com/quasylab/jspear/wiki/Class-SampleSet) models sets of system configurations, which are used for representing distributions of system configurations.

* Class [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) models a sequence of sets of system configurations (i.e., a sequence of [SampleSet\<T extends SystemState\>](https://github.com/quasylab/jspear/wiki/Class-SampleSet)), representing a sequence of distributions of system configurations.

* Class [PerturbedEvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence) models an evolution sequence (i.e. an [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence))under the effect of a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

* Class **SystemSpecification** models 


Then, there are several modules containing classes and interfaces allowing for 

* The module [ds](https://github.com/quasylab/jspear/wiki/Data-States) contains all classes and interfaces allowing for modelling _data states_, the _updates_ on data states, and the _functions_ and the _expressions_ over them, where a data status is the _current status_ of the application relevant data

* The module [controller](https://github.com/quasylab/jspear/wiki/Controllers) contains all classes and interfaces that allows for modelling _controllers_, where a controller is a program that, at each time instant, is able to read the date statue and to produce an effect, which consists in two entities: a list of updates on data state and the choice of the controller that will work at next instant of time.

* The module [distance](https://github.com/quasylab/jspear/wiki/Distance-expressions) contains all classes and interfaces that allows for modelling _distance expressions_, where a distance expression allows for quantifying the differences between the evolution of two systems.


* The module [perturbation](https://github.com/quasylab/jspear/wiki/Perturbations) contains all classes and interfaces that allows for modelling _perturbations_, where a perturbation affects the behaviour of systems by corrupting their data state at proper computation steps. Note that perturbations _evolve_ and _terminate_, namely: 1) at each computation step, a perturbation evolves to another perturbation that, in general, corrupts systems' data state in a different way; 2) after a proper number of computation steps, a perturbation terminates and will be no more able to corrupt systems' data state.


* The module [robtl](https://github.com/quasylab/jspear/wiki/RobtTL-formulae) contains all classes and interfaces that allow for modelling _RobTL formulae_, where a RobTL formula expresses a property of robustness of a system with respect to a given perturbation affecting its behaviour and a proper distance expression that quantifies the behavioural differences between the nominal system and the perturbed one.