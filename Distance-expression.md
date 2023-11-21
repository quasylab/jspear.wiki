Module distance contains the classes and interfaces that allows for modelling _distance expressions_. In detail:

* Interface **DistanceExpression** specifies _distance expressions_, which allows for defining _distances over evolution sequences_. The intuition is that distance expressions are constructed in a compositional way by means of suitable operators, and there is a class implementing the interface for each of those operators.

* Class **AtomicDistanceExpression** implements a distance expression parametric with respect to a _penalty function_ assigning a real number to each system configuration and a _ground distance_ over real. The distance applies to two distributions of configurations reached at the same computation step and computes the _Wasserstein lifting_ of the ground distance over the distributions of reals obtained by applying the penalty functions to the configurations.


* Class **AtomicDistanceExpressionLeq**,
* Class **AtomicDistanceExpressionGeq**,
* Class **MaxDistanceExpression**,
* Class **MinDistanceExpression**,
* Class **ConvexCombinationDistanceExpression**,
* Class **MaxIntervalDistanceExpression**,           
* Class **MinIntervalDistanceExpression**,
* Class **UntilDistanceExpression**,
* Class **ThresholdDistanceExpression**



### Class **AtomicDistanceExpression**



### Class **AtomicDistanceExpressionLeq**,
### Class **AtomicDistanceExpressionGeq**,
### Class **MaxDistanceExpression**,
### Class **MinDistanceExpression**,
### Class **ConvexCombinationDistanceExpression**,
### Class **MaxIntervalDistanceExpression**,           
### Class **MinIntervalDistanceExpression**,
### Class **UntilDistanceExpression**,
### Class **ThresholdDistanceExpression**


