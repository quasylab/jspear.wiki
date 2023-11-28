This class has the following instance variables:

* **lastGenerated**, which is a set of system configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>)

* **sequence**, which is a sequences of sets of system configuration (i.e. a list of [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>), where the last element of the list will always coincide with **lastGenerated**.

* **rg**, which is a [random generator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/RandomGenerator.html).

* **monitor**,