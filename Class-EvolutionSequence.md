This class modelling sequences of sets of system configurations has the following instance variables:

* **lastGenerated**, which is a set of system configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>)

* **sequence**, which is a sequence of sets of system configurations (i.e. a list of [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>), where the last element of the list will always coincide with **lastGenerated**.
All sets have the same number of configurations.
Moreover, given any set and the subsequent one, it always holds that for each configuration in the former set there is a configuration in the latter set that is reached from the previous one through one computation step, thus implying that the sequence models an evolution sequence.


* **rg**, which is a [random generator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/RandomGenerator.html).

* **monitor**,

The class has four constructors:

* the first constructor assigns to **rg** and **monitor** a given random generator and a given monitor and, then, creates a set of configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) of a given size by exploiting a given random generator of configurations. This set of configurations is assigned to **lastGenerated** and is the only set of configurations in **sequence**. 

* the second constructor differs from the previous one since the random generator is not given and a new random generator is created and assigned to **rg**.

* the third constructor receives the random generator, the monitor and the sequence of sets of configurations as arguments for **rg**, **monitor** and **sequence**, respectively, and assigns the last element of the sequence to **lastGenerated**.

* the fourth constructors exploits a given evolution sequence and a given position _n_ to construct a new evolution sequence having as sequence of sets of system configurations the first n element of the sequence of the given evolution sequence. 

The class has the following public methods:

* **length**, which returns the length of the sequence.

* **generateNextStep**, which returns a set of configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) obtained by taking, for each configuration in the current set, one of the configurations that can be reached in one computation step. 

* **generateUpTo**, which exploits method **generateNextStep** described above in order to generate, and add to **sequence**, a number of sets of configurations (i.e. sets of  [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) such that **sequence** reaches a length not less than a given number. 

* **get**, which returns the set of configurations (i.e., [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) in a given position in the sequence. Note that if the sequence is too short and that position does not exist, then by exploiting method **generateUpTo** a proper set of sets of configurations is generated and added to the sequence until the sequence reaches the required length.

* **select**, which returns the list of the sets of configurations (i.e., the list of [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) that appear in the sequence in-between two given positions. Note that if the sequence is too short and those positions do not exist, then by exploiting method **generateUpTo** a proper set of sets of configurations is generated and added to the sequence until the sequence reaches the required length.

* **select**, which differs from the previous one since only one position is given: the method returns the list of the sets of configurations (i.e., the list of [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/quasylab/jspear/wiki/Interface-SystemState)>) that appear in the sequence in between the beginning and the given position.

* **apply**, which returns a perturbed evolution sequence (i.e., a [PerturbedEvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence)) obtained by 