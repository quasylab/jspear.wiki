This class implementing [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) and modelling configurations affected by perturbations has two private final instance variables:

* **perturbedSystem**, which models a system configuration as a [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState).

* **perturbation**, which models a perturbation as a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation).

Method **getDataState** returns the data state in the configuration, by simply calling **getDataState** on the system configuration.

Method **setDataState** returns a new perturbed configuration having a system configuration with the same controller and environment of the current one and a given data state, and as perturbation the current one.

Method **sampleNext** obtains a new system configuration by applying **sampleNext** on the current configuration, modifies its data state by applying the effect of the perturbation, and returns the configuration obtained.

Method **setDataState** returns a new configuration .

Method **sampleNext** realises one computation step and perturbs the obtained configuration. 
Firstly, the method calls **method sampleNext** of [SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState) to **perturbedSystem**, thus realising a computation step unaffected by perturbation. In detail, that method firstly realises the task of the controller, by applying the method [next](https://github.com/quasylab/jspear/wiki/Interface-Controller) to **controller**, thus obtaining an _effect_ (i.e. an [EffectStep](https://github.com/quasylab/jspear/wiki/Record-Effect-Step)) consisting of a list of updates (i.e. a list of [DataStateUpdate](https://github.com/quasylab/jspear/wiki/Class-Data-State-Update)) and a new controller.
Then, a new system configuration is obtained, where:
1) the controller is that in the effect,
2) the environment is the current one,
3) the data state is obtained by firstly applying to the current data state the list of updates in the effect and, then, by applying the changes of the environment.

Such a configuration is then perturbed, meaning that the effects of the perturbation are applied to the data state.
Finally, the configuration obtained and the perturbation that will work at next step (obtained from the current one by method **next**) form the perturbed configuration returned by the method.
