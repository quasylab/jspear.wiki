Module **perturbations** contains classes and interfaces allowing for modelling _perturbations_.
In detail:

* Interface **Perturbation** specifies _perturbations_ that are applied to a sample set of systems and that affect the behaviour of those systems by perturbing the values of their data states. 

* Class **NonePerturbation** implements perturbations that do not affect the perturbed systems in any way.

* Class **AtomicPerturbation** implements perturbations that affect all systems in the sample set reached at a given computation step by corrupting their data state in the same way, namely by applying the same function. 

* Class **AfterPerturbation** implements perturbations that are applied after a timeout.

* Class **SequentialPerturbation** implements perturbations that consist of two body perturbations that are applied in sequel.

* Class **IterativePerturbation** implements perturbations that consist of a body perturbation that is applied a given number of times in sequel.

### Interface **Perturbation**.
This interface has five methods:
* **effect**, which returns the effect of the perturbation at the present computation step, modelled as an optional function over data state (namely, a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State).)
* **step**
* **isDone**
* **apply**
* **apply**


### Class **NonePerturbation**
### Class **AtomicPerturbation**
### Class **AfterPerturbation**
### Class **SequentialPerturbation**
### Class **IterativePerturbation**

