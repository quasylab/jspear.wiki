Module **RobTL formulae** contains classes and variables modelling RobTL formulas, their interpretations and sets of truth values. 
In detail:

* Interface **RobustnessFormulae** specifies _RobTL formulae_. Formulae are built compositionally by means of suitable operators. There is a class implementing the interface for each of those operators. 

* Interface **RobustnessFunction<T>** is parametric with respect a set **T** of truth values and specifies _interpretations of formulae_, namely mappings from an evolution sequence, a computation step and a size for perturbed sample sets to a truth value in **T**.  

* Interface **RobustnessFormulaVisitor<T>** is parametric with respect a set **T** of truth values and specifies _visitors_, which offers the methods that allow a formula to be equipped with its interpretation over **T**.

* Three classes model RobTL basic formulae:

> * Class **TrueRobustnessFormula** models the formula true.

> * Class **FalseRobustnessFormula** models the formula false.

> * Class **AtomicRobustnessFormula** models RobTL atomic formulae. An atomic formula is parametric with respect to a perturbation, which is applied to the nominal evolution sequence on which the formula is evaluated and originates a perturbed evolution sequence, a distance expression, which defines a distance between the two evolution sequences, a threshold, which is a value, and a relational operator that allows for comparing the distance between the two evolution sequences and the threshold.

* Four classes model RobTL formulae constructed by using boolean operators:

> * Class **NegationRobustnessFormula** models the negation of a RobTL formula:

> * Class **ConjunctionRobustnessFormula** models the conjunction of two RobTL formulae.

> * Class **DisjunctionRobustnessFormula** models the disjunction of two RobTL formulae.

> * Class **ImplicationRobustnessFormula** models the implication between two RobTL formulae.

* Three classes model RobTL formulae constructed by using temporal operators:

> * Class **AlwaysRobustnessFormula** models _always_ operator, which specifies that a RobTL formula must be satisfied in all instants a given time interval.

> * Class **EventuallyRobustnessFormula** models _eventually_ operator, which specifies that a RobTL formula must be satisfied in at least  on instant in a given time interval.

> * Class **UntilRobustnessFormula** models _until_ operator, which specifies how two RobTL formula must hold in a given time interval: the second one must be satisfied in an arbitrary instant in the interval, and the first one in all earlier instants.

### Interface **RobustnessFormulae**.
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


### Class **BooleanSemanticsVisitor**
This class implements **RobustnessFormulaVisitor<Boolean>**.

This class has a variable **parallel**, which.

The class offers the following methods, which returns functions mapping a triple consisting of an evolution sequence, a number of computation step and the size of perturbed sample set to a boolean.

* **evalTrue**, which returns a function mapping all triples to true.
* **evalFalse**, which returns a function mapping all triples to false.
* **evalAtomic**, which returns a function that 1) applies the perturbation in the formula to the step of evolution sequence with the given size, 2) computes the distance between the original evolution sequence and the perturbed one according to the distance expression in the formula, 3) applies the relational operator in the formula to the obtained distance and the threshold of the formula.
* **evalNegation**,
* **evalConjunction**,
* **evalDisjunction**,
* **evalAlways**,
* **evalEventually**,
* **evalUntil**,
