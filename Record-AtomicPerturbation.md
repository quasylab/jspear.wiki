

This record implementing interface [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation) has two instance variables:
* **afterSteps**, which consists in the number of time steps to wait before applying the effects of the perturbation.
* **perturbationFunction**, which models the effects of the perturbation as a random function over data states (i.e. a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State)).

The three non-default methods of the interface are implemented as follows:
* **isDone** returns false.
* **effect** returns either **perturbationFunction**, if the timeout **afterSteps** has not yet expired, or optional.empty( ), otherwise.
* **next** returns either an harmless perturbation, if the timeout has not yet expired, or an atomic perturbation having the same effect and the decremented timeout.

