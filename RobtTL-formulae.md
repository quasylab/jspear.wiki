Module **robtl** contains the following interfaces:

* Interface [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormula) specifies _RobTL formulae_. Formulae are built compositionally by means of suitable operators. There is a class implementing this interface for each of those operators. 

* Interface [RobustnessFunction<T>](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFunction) is parametric with respect a set **T** of truth values and specifies _interpretations of formulae_, namely mappings from a triple consisting of an evolution sequence (i.e. an [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence/)), a computation step and a size for perturbed sample sets ([SampleSet](https://github.com/quasylab/jspear/wiki/Interface-SampleSet/)\<[PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSequence/)\>) XXXXXXXXXXXXXX, to a truth value in **T**.  

* Interface [RobustnessFormulaVisitor<T>](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormulaVisitor) is parametric with respect a set **T** of truth values and specifies _visitors_, which offer the methods that allow a formula to be equipped with its interpretation over **T**.

Three classes model constant formulae:

* Class [TrueRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula) models the formula true.

* Class [FalseRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-FalseRobustnessFormula) models the formula false.

* Class [AtomicRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-AtomicRobustnessFormula) models RobTL atomic formulae. An atomic formula is parametric with respect to: 1) a perturbation (i.e. a [Perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation)), which is applied to the nominal evolution sequence (an [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence)) and at the computation step on which the formula is evaluated, thus originating a perturbed evolution sequence (a [PerturbedEvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence)); 2) a distance expression (a [DistanceExpression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression)), which defines a distance between the original and the perturbed evolution sequences; 3) a threshold, which is a real value; and 4) a relational operator that allows for comparing the distance between the two evolution sequences and the threshold.

Four classes model RobTL formulae constructed by using boolean operators:

* Class [NegationRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-NegationRobustnessFormula) models the negation of a RobTL formula:

* Class [ConjunctionRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-ConjunctionRobustnessFormula) models the conjunction of two RobTL formulae.

* Class [DisjunctionRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-DisjunctionRobustnessFormula) models the disjunction of two RobTL formulae.

* Class [ImplicationRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-ImplicationRobustnessFormula) models the implication between two RobTL formulae.

Three classes model RobTL formulae constructed by using temporal operators:

* Class [AlwaysRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-AlwaysRobustnessFormula) models _always_ temporal operator, which specifies that an argument RobTL formula must be satisfied in all instants in a given time interval.

* Class [EventuallyRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-EventuallyRobustnessFormula) models _eventually_ temporal operator, which specifies that an argument RobTL formula must be satisfied in at least one instant in a given time interval.

* Class [UntilRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-UntilRobustnessFormula) models _until_ temporal operator, which specifies how two arguments RobTL formulae must hold in a given time interval: the second one must be satisfied in an arbitrary instant in the interval, and the first one in all earlier instants.

Two classes model visitors over booleans and [TruthValues](https://github.com/quasylab/jspear/wiki/Class-TruthValues).

* Class [BooleanSemanticsVisitor](https://github.com/quasylab/jspear/wiki/Class-BooleanSemanticsVisitor)
This class implements **RobustnessFormulaVisitor<Boolean>**.





### Interface RobustnessFormulae**.
This interface has the following methods:
* **eval**, which exploits a visitor of type **T** to equip the formula with an interpretation over **T**.
* **getBooleanEvaluationFunction**, a static method that returns an interpretation over booleans.
* **getThreeValuedEvaluationFunction**, a static method that returns an interpretation over elements in **TruthValues**.

### Interface **RobustnessFunction<T>**.
This interface has the method **eval**, which interprets an evolution sequence, a computation step and a size for perturbed sample sets by mapping them to a truth value in **T**.

### Interface **RobustnessFormulaVisitor<T>**.
For each operator over formulae, namely for each class implementing **RobustnessFormula**, this interface offers a suitable method that, given a formula constructed by applying that operator as outermost one, returns an interpretation over **T**. 
Moreover, the interface has method **eval**, which can be applied to any formula, independently on its structure, and returns the interpretation over **T**.

### Class **TrueRobustnessFormula**.
This class implements **RobustnessFormula**. 
Method **eval** returns the interpretation of the formula by calling method **evalTrue** on the given visitor.

### Class **FalseRobustnessFormula**.
This class implements **RobustnessFormula** 
Method **eval** returns the interpretation of the formula by calling method **evalFalse** on the given visitor.

### Class **AtomicRobustnessFormula**.
This class implements **RobustnessFormula**. The class has four private final variables:
* **perturbation**, which models the perturbation that is applied to the evolution sequence.
* **relop**, which is the relational operator used to compare di distance between the nominal and the perturbed evolution sequence with respect to the threshold.
* **expr**, which is a distance expression that models the distance between the nominal and the perturbed evolution sequences.
* **threshold**, which is a real modelling the threshold.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalAtomic** on the given visitor.

### Class **NegationRobustnessFormula**.
This class implements **RobustnessFormula**.

The class has the private final variable **formula**, which models the RobTL formula that is negated.
A get method for this argument formula is provided.

Method **eval** returns the interpretation of the formula by calling method **evalNegation** on the given visitor.


### Class **ConjunctionRobustnessFormula**
This class implements **RobustnessFormula**.

The class has the private final variables **leftFormula** and **rightFormula**, which model the two RobTL formulae to which conjunction is applied.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalConjunction** on the given visitor.


### Class **DisjunctionRobustnessFormula**
This class implements **RobustnessFormula**.

The class has the private final variables **leftFormula** and **rightFormula**, which model the two RobTL formulae to which disjunction is applied.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalDisjunction** on the given visitor.

### Class **ImplicationRobustnessFormula**
This class implements **RobustnessFormula**.

The class has the private final variables **leftFormula** and **rightFormula**, which model the two RobTL formulae to which implication is applied.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalImplication** on the given visitor.


### Class **AlwaysRobustnessFormula**
This class implements **RobustnessFormula**.

The class has three private final variables:
* **formula**, which models the RobTL formula that must be satisfied in all instants of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formula and the bounds of the interval are provided.

Method **eval** returns the interpretation of the formula by calling method **evalAlways** on the given visitor.




### Class **EventuallyRobustnessFormula**
This class implements **RobustnessFormula**.

The class has three private final variables:
* **formula**, which models the RobTL formula that must be satisfied in at least one instant of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formula and the bounds of the interval are provided.

Method **eval** returns the interpretation of the formula by calling method **evalEventually** on the given visitor.


### Class **UntilRobustnessFormula**
This class implements **RobustnessFormula**.

The class has four private final variables:
* **leftFormula**, which models the RobTL formula that must be satisfied in all instants until the second is.
* **rightFormula**, which models the RobTL formula that must be satisfied in an arbitrary instant of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formulae and the bounds of the interval are provided.

Method **eval** returns the interpretation of the formula by calling method **evalUntil** on the given visitor.


* Class [BooleanSemanticsVisitor](https://github.com/quasylab/jspear/wiki/Class-BooleanSemanticsVisitor)
This class implements **RobustnessFormulaVisitor<Boolean>**.

This class has a variable **parallel**, which.

The method **eval**, which simply calls method **eval** of the given formula, and the following methods: 

* **evalTrue**, which takes a RobTL formula true and returns a function mapping all triples to true.
* **evalFalse**, which takes a RobTL formula false and returns a function mapping all triples to false.
* **evalAtomic**, which takes an atomic formula and returns a function that 1) applies the perturbation in the formula to the elements of the triple, 2) computes the distance between the evolution sequence in the triple and the perturbed one according to the distance expression in the formula, 3) applies the relational operator in the formula to the obtained distance and the threshold in the formula.
* **evalNegation**, which takes a formula consisting of the negation of an argument formula, obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple to the negation of the result obtained by applying the interpretation of the argument formula to that triple.
* **evalConjunction**, which takes a formula consisting of the conjuntion of two argument formulae, obtains the interpretations of the argument formulae through method **eval**, and returns a function mapping a triple to the conjunction of the results obtained by applying the interpretations of the argument formulae to that triple.
* **evalDisjunction**, which is similar to **evalConjunction**.
* **evalImplication**, which is similar to **evalConjunction**.
* **evalAlways**, which takes a formula consisting of an always of an argument formula, obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple to the conjunction of the results obtained by applying the interpretation of the argument formula to all triples obtained by replacing the step element with the step delayed by an element of the interval. The interpretation of the argument formula to all triples is applied either in parallel, or sequentially, depending on the value of the variable **parallel**. 
* **evalEventually**, , which is similar to **evalAlways**.
* **evalUntil**,, which is similar to **evalUntil**.
