

This class implements interface [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula/_edit). The class has four private final variables:
* **perturbation**, which models the perturbation that is applied to the evolution sequence.
* **relop**, which is the relational operator used to compare di distance between the nominal and the perturbed evolution sequence with respect to the threshold.
* **expr**, which is a distance expression that models the distance between the nominal and the perturbed evolution sequences.
* **threshold**, which is a real modelling the threshold.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalAtomic** on the given visitor.

