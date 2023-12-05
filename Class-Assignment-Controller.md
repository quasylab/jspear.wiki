

This class implements [Controller](https://github.com/quasylab/jspear/wiki/Interface-Controller/). The class has two private final instance variables:
* **assignments**, which is a list of updates (i.e. a list of [DataStateUpdate](https://github.com/quasylab/jspear/wiki/Class-Data-State-Update)).
* **controller**, which is the controller.

Method **next** returns the effect of **controller** (namely an [EffectStep](https://github.com/quasylab/jspear/wiki/Record-Effect-Step)) with the updates concatenated with those in **assignments**. 
Technically, method **applyBefore** of class [EffectStep](https://github.com/quasylab/jspear/wiki/Record-Effect-Step) is exploited to obtain such a concatenation.

