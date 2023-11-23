* Interface **SystemState** specifies system configurations. 

* Class **ControlledSystem** models system configurations consisting of a _controller_, an _environment_ and a _data state_.

* Class **PerturbedSystem** models system configurations affected by a perturbation. 

* Class **SampleSet** models sets of system configurations, which are used for representing distributions of system configurations.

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

Method **setDataState** returns a new configuration with the same controller and environment of the current one and a new data state.

Method **sampleNext** applies the method **next** to controller, thus obtaining an effect, which is a [Effect](https://github.com/quasylab/jspear/wiki/Controller).
Then, the methods returns a new system configuration, where:
1) the controller is that in the effect,
2) the environment is the current one,
3) the data state is obtained by firstly applying to the current data state the list of updates in the effect and, then, by applying the changes of the environment.

### Class **PerturbedSystem**.
This class implements **SystemState**.

The class has the following private final instance variables:
* **perturbedSystems**, which models a system configuration as a **SystemState**.
* **perturbation**, which models a perturbation as a [Perturbation](https://github.com/quasylab/jspear/wiki/Perturbations).

Method **getDataState** simply calls **getDataState** on the system configuration.

Method **setDataState** returns a new perturbed system having as system configuration that obtained by calling **setDataState** on the current system configuration and as perturbation the current one.

Method *sampleNext* obtains a new system configuration by applying **sampleNext** on the current configuration, modifies its data state by applying the effect of the perturbation, and returns the configuration obtained.




### Class **SampleSet<T extends SystemState**.
This class has a private final variable **states**, which implements a set of configurations as a list of **SystemState**.

The class has the following public methods:

* **add**, which adds a given state to the set.

* **size**, which returns the cardinality of the set.

* **evalPenaltyFunction**, which firstly evaluates in parallel a given expression (which is a [DataStateExpression](https://github.com/quasylab/jspear/wiki/Data-state)) on the data state of each system configuration in the set, then inserts the obtained results in an ordered array, and finally returns that array. 

* **distance**, which returns the distance between the current sample set and a given one according to a given distance expression, which is a [DistanceExpression](https://github.com/quasylab/jspear/wiki/distances)), and a given ground distance on real values, which is a binary operator over reals. In detail, the method first exploits method **evalPenaltyFunction** to evaluate a given expression on the data state of each system configuration in the set and on the data state of each system configuration in the argument sample set. Then, the methods returns the distance between the two sets of obtained values, which is computed as the Wasserstein lifting of the ground distance. In particular, the  Wasserstein lifting is computed by private method computeDistance.

* **distance**, which differs from the previous one since the ground distance between two reals is not given as an argument operator, since the absolute value of their difference is used. This method exploits the previous one.

* **distanceLeq**, which differs from the previous one since  the ground distance between two reals is the maximum between zero and the difference between the second and the first.

* **distanceGeq**, which differs from the previous one since since the ground distance between the two reals is obtained by exchanging their roles.
 

