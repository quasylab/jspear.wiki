Module **perturbations** contains classes and interfaces allowing for modelling _perturbations_.
In detail:

* Interface **Perturbation** specifies _perturbations_ that are applied to a sample set of system configurations and that affect the behaviour of those systems by perturbing the values of their data states. 

* Class **NonePerturbation** implements perturbations that do not affect the perturbed systems in any way, since they do not corrupt the values stored in data states.

* Class **AtomicPerturbation** implements perturbations that affect all system configurations in the sample set reached at a given computation step by corrupting their data states in the same way, namely by applying the same function over data states. 

* Class **AfterPerturbation** implements perturbations that are applied after a timeout.

* Class **SequentialPerturbation** implements perturbations that consist of two body perturbations that are applied in sequel.

* Class **IterativePerturbation** implements perturbations that consist of a body perturbation that is applied a given number of times in sequel.

### Interface **Perturbation**.
This interface has five methods:
* **effect**, which returns the effect of the perturbation at the present computation step, modelled as an optional random function over data state (namely, a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).)
* **step**, which returns the perturbation that will be applied at next computation step.
* **isDone**, which returns if the perturbation has terminated its effects.
* **apply**, a default method that applies the effect of the perturbation on a data state, thus producing a new data state. 
* **apply**, a default method that applies the perturbation on a system configurations, thus producing a perturbed system configuration, which is a pair consisting of the original system configuration with the data state corrupted by the effect of the perturbation and the configuration itself. Namely, the method takes a [SystemState](https://github.com/quasylab/jspear/wiki/System) and returns a [PerturbedSystem](https://github.com/quasylab/jspear/wiki/System).


### Class **NonePerturbation**
### Class **AtomicPerturbation**
### Class **AfterPerturbation**
### Class **SequentialPerturbation**
### Class **IterativePerturbation**

