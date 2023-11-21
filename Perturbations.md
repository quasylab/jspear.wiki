Module **perturbations** contains classes and interfaces allowing for modelling _perturbations_.
In detail:

* Interface **Perturbation** specifies _perturbations_ that are applied to a sample set of system configurations.

* Class **NonePerturbation** implements harmless perturbations.

* Class **AtomicPerturbation** implements perturbations that affect all system configurations in the sample set that will be reached from the current one after a given number of computation steps. More precisely, all those system configurations will be corrupted in the same way, namely by corrupting their data state by applying the same function over data states. 

* Class **SequentialPerturbation** implements the sequential composition of two perturbations.

* Class **IterativePerturbation** implements the iteration of perturbations.

* Class **AfterPerturbation** implements 


### Interface **Perturbation**.
This interface has five methods:
* **effect**, which returns the effect of the perturbation at the present computation step, modelled as an optional random function over data states (namely, a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).)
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
This record implementing **Perturbation** has two instance variables:
* **first**, which is the first perturbation that is applied.
* **second**, which is the perturbation that will be applied after the termination of the first.

The three non-default methods of the interface are implemented as follows:
* **isDone** returns true if and only if both perturbations have terminated.
* **effect** returns either the effect of the first perturbation, if it has not yet terminated, or the effect of the second one, otherwise.
* **next** returns either the perturbation that follows the first composed in sequel with the second, if the first has not yet terminated, or perturbation that follows the second, otherwise.

### Class **IterativePerturbation**
This record implementing **Perturbation** has two instance variables:
* **replica**, which gives the number of times the body perturbation must be iterated.
* **body**, which is the perturbation that will be iterated.

The three non-default methods of the interface are implemented as follows:
* **isDone** returns true if and only if the number of remaining iterations is zero.
* **effect** returns either the effect of the body perturbation, if the number of remaining iterations is positive, or **optional.empty( )**, otherwise.
* **next** returns either the perturbation that follows the body perturbation composed in sequel with the body perturbation, if the number of remaining iterations is positive, or the empty perturbation, otherwise.

### Class **AfterPerturbation**