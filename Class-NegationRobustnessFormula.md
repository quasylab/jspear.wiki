


This class implements [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula/_edit)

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
