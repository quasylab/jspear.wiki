This class extending [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) and modelling evolution sequences affected by a perturbation has an instance variable:

* **p**, which is a perturbation (i.e. a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

The class has a constructor, which constructs a perturbed evolution sequence from a given evolution sequence

Method **generatenextStep** 

which returns a set of configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) obtained by taking, for each configuration in the current set, one of the configurations that can be reached in one computation step. 

Method **doApply** applies the effect (which is an [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)<[DataStateFunction](https://github.com/quasylab/jspear/wiki/Interface-Data-State-Function)>) of perturbation **p**  to each configuration  in a given set of configurations ([SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>), thus obtaining a set of perturbed configurations ([SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystem)>), where each perturbed configuration consists in: 1) a configuration in the given set whose data state ([DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)) component has been modified by the effect of **p**; and 2) the perturbation **p**.