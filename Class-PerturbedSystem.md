This class implementing [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) and implementing configurations affected by perturbations has two private final instance variables:

* **perturbedSystems**, which models a system configuration as a [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState).

* **perturbation**, which models a perturbation as a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation).

Method **getDataState** simply calls **getDataState** on the system configuration.

Method **setDataState** returns a new perturbed system having as system configuration that obtained by calling **setDataState** on the current system configuration, and as perturbation the current one.

Method **sampleNext** obtains a new system configuration by applying **sampleNext** on the current configuration, modifies its data state by applying the effect of the perturbation, and returns the configuration obtained.

