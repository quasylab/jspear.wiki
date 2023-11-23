* Interface **SystemState** specifies system configurations. 

* Class **ControlledSystem** models system configurations consisting of a _controller_, an _environment_ and a _data state_.

* Class **PerturbedSystem** models system configurations affected by a perturbation.

* Class **SampleSet** models a set of system configurations, which is used for representing a distribution of system configurations.

* Class **EvolutionSequence** models a sequence of sets of system configurations, representing a sequence of distributions of system configurations.

* Class **PerturbedEvolutionSequence** models an evolution sequence under the effect of a perturbation.

* Class **SystemSpecification** models 


### Interface **SystemState**. 
This interface has the following methods
* **getDataState**, which returns the data state of the current system configuration.
* **setDataState**, which returns a new configuration obtained from the current one by replacing the data state with a given one.
* **sampleNext**, which returns one configuration chosen probabilistically among those that can be reached from the current one through one computation step.
* **apply**, which is a default method that returns a new configuration obtained from the current one by applying a given function to the data state.

Moreover, the interface offers several utility methods allowing for monitoring simulations.

### Class **ControlledSystem**.
This class implements **SystemState**.

The class has the following private final instance variables:
* **controller**, which models the controller, as a [Controller](https://github.com/quasylab/jspear/wiki/Controller).
* **environment**, which models the environment, as a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).
* **state**, which models the data state, as a [DataState](https://github.com/quasylab/jspear/wiki/Data-State).

Method **getDataState** returns the data state.
Method **sampleNext** applies the method next to controller, thus obtaining an effect
