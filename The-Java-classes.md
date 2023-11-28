
***
Let us now explore the back-end of STARK.

There are several classes and interfaces allowing for modelling [systems](https://github.com/quasylab/jspear/wiki/Systems) and their evolutions. More precisely, these classes and interfaces allow for modelling [system configurations](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#evolution-sequences), sets of system configurations representing [distributions over system configurations](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool) and sequences of sets of system configurations representing [evolution sequences](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#evolution-sequences).

Then, there are several modules that group classes and interfaces modelling specific aspects:

* The module [ds](https://github.com/quasylab/jspear/wiki/Data-States) contains all classes and interfaces allowing for modelling [data states](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool), the [updates](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool) on data states, and the [functions](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool) and the [expressions](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool) over them, where a data state is the current state of the [data space](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool). 

* The module [controller](https://github.com/quasylab/jspear/wiki/Controllers) contains all classes and interfaces that allows for modelling _controllers_, where a controller is an [agent](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool) that, at each time instant, is able to read the date state and to produce an [effect](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool), which consists in two entities: a list of updates on data state and the choice of the controller that will work at next instant of time.

* The module [distance](https://github.com/quasylab/jspear/wiki/Distance-expressions) contains all classes and interfaces that allows for modelling [distance expressions](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool), where a distance expression allows for quantifying the differences between the evolution of two systems.


* The module [perturbation](https://github.com/quasylab/jspear/wiki/Perturbations) contains all classes and interfaces that allows for modelling [perturbations](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool), where a perturbation affects the behaviour of systems by corrupting their data state at proper computation steps. Note that perturbations _evolve_ and _terminate_, namely: 1) at each computation step, a perturbation evolves to another perturbation that, in general, corrupts systems' data state in a different way; 2) after a proper number of computation steps, a perturbation terminates and will be no more able to corrupt systems' data state.


* The module [robtl](https://github.com/quasylab/jspear/wiki/RobtTL-formulae) contains all classes and interfaces that allow for modelling [RobTL formulae](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool), where a RobTL formula expresses a property of robustness of a system with respect to a given perturbation affecting its behaviour and a proper distance expression that quantifies the behavioural differences between the nominal system and the perturbed one.