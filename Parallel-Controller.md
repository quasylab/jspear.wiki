





This class implements [Controller](https://github.com/quasylab/jspear/wiki/Controller/). 

The class has two private final instance variables:
* **leftController**, which is one of the two controllers running in parallel.
* **rightController**, which is the other controller running in parallel.

Method **next** returns the effect obtained by the parallel application of the effects obtained by applying **next** to **leftController** and to **rightController**. This parallel application of effects is obtained by exploiting method **parallel** of **EffectStep**.


### Class **ProbabilisticInterleavingController**

This class implements **Controller**. The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is one of the two controllers running in interleaving.
* **rightController**, which is the other controller running in interleaving.

Method **next** generates a random number.
If this number is less than **p**, then **leftController** moves, otherwise **rightController** moves.
In the former case, the method obtains an effect by calling the method **next** of **leftController** and returns it after having composed its new controller in probabilistic interleaving with **rightController**.
In the latter case, the method obtains an effect by calling the method **next** of **rightController** and returns it after having composed its new controller in probabilistic interleaving with **leftController**.

