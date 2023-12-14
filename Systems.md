The classes and interfaces modelling systems and their evolutions are the following:

* Interface [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) specifies [system configurations](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#evolution-sequences).

* Class [ControlledSystem](https://github.com/quasylab/jspear/wiki/Class-ControlledSystem) models system configurations consisting of a _data state_ (i.e., a [DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)), a _controller_ (i.e., a [Controller](https://github.com/quasylab/jspear/wiki/Interface-Controller)), and an _environment_ (i.e., a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Interface-Data-State-Function)).

* Class [PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystem) models system configurations (i.e., [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)) affected by a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

* Class [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)\<T extends [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)\> models sets of system configurations, which are used for representing distributions of system configurations. 


* Class [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) models sequences of sets of system configurations (i.e., sequences of [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)\<T extends [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)\>, representing sequences of distributions of system configurations. These sequences are used to model [evolution sequences](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#evolution-sequences).


* Class [PerturbedEvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence) models evolution sequences (i.e., [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence)) under the effect of a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

* Interface [SimulationMonitor](https://github.com/quasylab/jspear/wiki/Interface-SimulationMonitor) specifies monitors for simulations.

* Class [ConsoleMonitor](https://github.com/quasylab/jspear/wiki/Class-ConsoleMonitor) implements [SimulationMonitor](https://github.com/quasylab/jspear/wiki/Interface-SimulationMonitor) and allows for monitoring a simulation by having a feedback whenever a new computation step is completed.

* Class [SystemSpecification](https://github.com/quasylab/jspear/wiki/Class-SystemSpecification) provides the methods allowing for carrying out the analysis on a given system specification.






