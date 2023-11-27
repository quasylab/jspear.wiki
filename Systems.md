The classes and interfaces modelling systems and their evolutions are the following:

* Interface [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) specifies _system configurations_. 

* Class [ControlledSystem](https://github.com/quasylab/jspear/wiki/Class-ControlledSystems) models system configurations consisting of a _data state_ (i.e., a [DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)), a _controller_ (i.e., a [Controller](https://github.com/quasylab/jspear/wiki/Interface-Controller)), and an _environment_ (i.e., a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Interface-Data-State-Function)).

* Class [PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystems) models system configurations (i.e., [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)) affected by a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

* Class [SampleSet\<T extends SystemState\>](https://github.com/quasylab/jspear/wiki/Class-SampleSet) models sets of system configurations, which are used for representing distributions of system configurations.

* Class [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) models a sequence of sets of system configurations (i.e., a sequence of [SampleSet\<T extends SystemState\>](https://github.com/quasylab/jspear/wiki/Class-SampleSet)), representing a sequence of distributions of system configurations.

* Class [PerturbedEvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence) models an evolution sequence (i.e. an [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence))under the effect of a perturbation (i.e., a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)).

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
There are three methods that can be viewed as tailored version of **distance** and that do not have the ground distance as an argument:

> **distance**, where the ground distance between two reals is the absolute value of their difference.

>  **distanceLeq**, where the ground distance between two reals is the maximum between zero and the difference between the second and the first.

>  **distanceGeq**, where the ground distance between two reals is the maximum between zero and the difference between the first and the second.

* **bootstrapDistance**, which returns the bounds of the confidence interval of the distance between the current sample set and a given one according to a given distance expression, which is a [DistanceExpression](https://github.com/quasylab/jspear/wiki/distances)), a given distance on sets of real values, which is a binary operator over arrays of reals, a given number of application of bootstrapping, and a given quantile of standard-normal distribution.
There are three methods that can be viewed as tailored version of **bootstrapDistance** and that do not have the ground distance over sets of reals as an argument:

> **bootstrapDistance**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the absolute value of their difference.

> **bootstrapDistanceLeq**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the maximum between zero and the difference between the second and the first.

> **bootstrapDistanceGeq**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the maximum between zero and the difference between the first and the second.


* **replica**, which returns a new sample set containing a given number of copies of each configuration in the sample set.

* **apply**, which returns a new sample set obtained by applying a given function to all elements to the current sample set.
