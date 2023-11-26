
This interface has five instance methods:
* **effect**, which returns the _effect_ of the perturbation at the present computation step, modelled as an optional random function over data states (namely, an [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)<[DataStateFunction](https://github.com/quasylab/jspear/wiki/Interface-Data-State-Function)>).
* **step**, which returns the perturbation that will be applied at next computation step.
* **isDone**, which returns if the perturbation has terminated its effects, namely it is able to modify the data state neither at present step nor in the future.
* **apply**, a default method that applies the effect of the perturbation on a given data state (i.e. [DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)), thus producing a new data state ([DataState](https://github.com/quasylab/jspear/wiki/Class-DataState)). 
* **apply**, a default method that applies the perturbation on a given system configuration (i.e. [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)), thus producing a perturbed system configuration, which is a pair consisting of the original system configuration with the data state corrupted by the effect of the perturbation and the perturbation itself. Namely, the method takes a [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) and returns a [PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystem).


