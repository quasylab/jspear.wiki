This class implementing [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) and modelling configurations affected by perturbations has two private final instance variables:

* **perturbedSystems**, which models a system configuration as a [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState).

* **perturbation**, which models a perturbation as a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation).

Method **getDataState** returns the data state in the configuration, by simply calling **getDataState** on the system configuration.

Method **setDataState** returns a new perturbed configuration having as system configuration the current one with the data state replaced by a given one, and as perturbation the current one.

Method **sampleNext** obtains a new system configuration by applying **sampleNext** on the current configuration, modifies its data state by applying the effect of the perturbation, and returns the configuration obtained.

