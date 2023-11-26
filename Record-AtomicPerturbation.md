

This record implementing interface [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation) has two instance variables:
* **afterSteps**, which consists in the number of time steps to wait before applying the effects of the perturbation.
* **perturbationFunction**, which models the effects of the perturbation as a random function over data states (i.e. a [DataStateFunction](https://github.com/quasylab/jspear/wiki/Data-State)).

The three non-default methods of the interface are implemented as follows:
* **isDone** returns false.
* **effect** returns either **perturbationFunction**, if **afterSteps** is not positive, or [optional.empty( )](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html#empty--), otherwise.
* **next** returns either an harmless perturbation, if the timeout has not yet expired, or an atomic perturbation having the same effect and the decremented timeout.

