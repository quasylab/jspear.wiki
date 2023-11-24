
This class implements [Controller](https://github.com/quasylab/jspear/wiki/Interface-Controller). The class has two private final instance variables:
* **action**, which is a random function mapping a data state (i.e a [DataState](https://github.com/quasylab/jspear/wiki/Class-Data-State)) to a list of updates (i.e. a list of [DataStateUpdate](https://github.com/quasylab/jspear/wiki/Class-Data-State-Update)).
* **controller**, which is the controller that will run at next step.

Method **next** returns an effect (i.e. a [EffectStep](https://github.com/quasylab/jspear/wiki/Record-Effect-Step)) consisting of the list of updates obtained by applying the function **action** on the current data state, and **controller**.

