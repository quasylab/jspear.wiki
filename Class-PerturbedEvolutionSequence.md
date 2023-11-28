This class extends [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence).

The class has a private variable **p**, which is a perturbation (i.e. a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

The class has a constructor, 

Method **generatenextStep** 

which returns a set of configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) obtained by taking, for each configuration in the current set, one of the configurations that can be reached in one computation step. 

Method **doApply**