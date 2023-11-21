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

### Interface DistanceExpression.
This interface has two main methods:
* **compute**, which evaluates the distance between two evolution sequences given as parameters at a computation step given as parameter.
* **evalCI**, which, besides making the same calculation of **compute**, computes the related confidence interval by means of the bootstrap method with respect to a number of repetitions and a desired coverage probability given as parameter.

The classes implementing the interface define these methods inductively with respect to the structure of distance expressions. 

### Class **AtomicDistanceExpression**
This class implementing **DistanceExpression** has two private final variable:
* **rho**, which models the penalty function over system configurations as an expression over their data states.
* **distance**, which models the ground distance over reals as a binary operator over reals.

Methods **compute** extract from the two given evolution sequences the two sample sets of system configurations representing the two distributions over system configurations reached at the given computation step. Then, the penalty function modelled by **rho** is applied to each element in the two sample sets and the Wasserstein lifting of the ground distance over reals modelled by **distance** is computed, where, technically, such a computation is obtained by exploiting method **distance** of [SampleSet<Controller>](https://github.com/quasylab/jspear/wiki/Systems), where this class implements sample sets.

Methods **evalCI** works as **compute** and, furthermore, it applies the bootstrap method to compute the confidence interval by exploiting the method **bootstrapDistance** of [SampleSet<Controller>](https://github.com/quasylab/jspear/wiki/Systems).



### Class **AtomicDistanceExpressionLeq**,
### Class **AtomicDistanceExpressionGeq**,
### Class **MaxDistanceExpression**,
### Class **MinDistanceExpression**,
### Class **ConvexCombinationDistanceExpression**,
### Class **MaxIntervalDistanceExpression**,           
### Class **MinIntervalDistanceExpression**,
### Class **UntilDistanceExpression**,
### Class **ThresholdDistanceExpression**


