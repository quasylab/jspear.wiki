

This class implements **Controller**. The class has two private final instance variables:
* **assignments**, which is a list of updates.
* **controller**, which is the controller.

Method **next** returns the effect of **controller** with the updates concatenated with those in **assignment**. 
Technically, method **applyBefore** of class **EffectStep** is exploited to obtain such a concatenation.

