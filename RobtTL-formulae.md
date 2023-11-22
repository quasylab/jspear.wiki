Module **RobTL formulae** contains classes and variables modelling RobTL formulas. In detail:

* Interface **RobustnessFormulae** specifies _RobTL formulae_. Formulae are built compositionally by means of suitable operators. There is a class implementing the interface for each of those operators. 

* Interface **RobustnessFunction<T>** is parametric with respect a set **T** of truth values and specifies _interpretations of formulae_, namely mappings from an evolution sequence, a computation step and a size for perturbed sample sets to a truth value in **T**.  

* Interface **RobustnessFormulaVisitor<T>** is parametric with respect a set **T** of truth values and specifies _visitors_, which offers the methods that allow a formula to be equipped with its interpretation over **T**.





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





