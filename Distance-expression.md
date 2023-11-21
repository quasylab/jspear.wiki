Module distance contains the classes and interfaces that allows for modelling _distance expressions_. In detail:

* Interface **DistanceExpression** specifies _distance expressions_, which allows for defining _distances over evolution sequences_. The intuition is that distance expressions are constructed in a compositional way by means of suitable operators, and there is a class implementing the interface for each of those operators.

* Class **AtomicDistanceExpression** 
* Class **AtomicDistanceExpressionLeq**,
* Class **AtomicDistanceExpressionGeq**,
* Class **MaxDistanceExpression**,
* Class **MinDistanceExpression**,
* Class **ConvexCombinationDistanceExpression**,
* Class **MaxIntervalDistanceExpression**,           
* Class **MinIntervalDistanceExpression**,
* Class **UntilDistanceExpression**,
* Class **ThresholdDistanceExpression**
