Module **perturbations** contains classes and interfaces allowing for modelling _perturbations_.
In detail:

* Interface **Perturbation** specifies _perturbations_ that are applied to a sample set of system configurations and that affect the behaviour of those systems by perturbing the values of their data states. 

* Class **NonePerturbation** implements perturbations that do not affect the perturbed systems in any way, since they do not corrupt the values stored in data states.

* Class **AtomicPerturbation** implements perturbations that affect all system configurations in the sample set reached at a given computation step by corrupting their data states in the same way, namely by applying the same function over data states. 

* Class **SequentialPerturbation** implements perturbations that consist of two body perturbations that are applied in sequel.

* Class **IterativePerturbation** implements perturbations that consist of a body perturbation that is applied a given number of times in sequel.

* Class **AfterPerturbation** implements perturbations that are applied after a timeout.


### Interface **Perturbation**.
This interface has five methods:
* **effect**, which returns the effect of the perturbation at the present computation step, modelled as an optional random function over data state (namely, a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).)
* **step**, which returns the perturbation that will be applied at next computation step.
* **isDone**, which returns if the perturbation has terminated its effects.
* **apply**, a default method that applies the effect of the perturbation on a data state, thus producing a new data state. 
* **apply**, a default method that applies the perturbation on a system configurations, thus producing a perturbed system configuration, which is a pair consisting of the original system configuration with the data state corrupted by the effect of the perturbation and the configuration itself. Namely, the method takes a [SystemState](https://github.com/quasylab/jspear/wiki/System) and returns a [PerturbedSystem](https://github.com/quasylab/jspear/wiki/System).


### Class **NonePerturbation**.
This class implementing **Perturbation** realises the three non-default methods of the interface as follows:
* **isDone** returns true.
* **effect** returns  **optional.empty( )**.
* **next** returns this.

### Record **AtomicPerturbation**.
This record implementing **Perturbation** has two instance variables:
* **afterSteps**, which consists in the number of time steps to wait before applying the effect of the perturbation.
* **perturbationFunction**, which models the effect of the perturbation as a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).

The three non-default methods of the interface are implemented as follows:
* **isDone** returns false.
* **effect** returns either **perturbationFunction**, if the timeout **afterSteps** has not yet expired, or optional.empty( ), otherwise.
* **next** returns either the interface constant **NONE**, which is a **NonePerturbation**, if the timeout has not yet expired, or an atomic perturbation having the same effect and the decremented timeout.

### Class **SequentialPerturbation**

### Class **IterativePerturbation**

### Class **AfterPerturbation**