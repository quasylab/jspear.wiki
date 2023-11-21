Module distance contains the classes and interfaces that allows for modelling _distance expressions_. In detail:

* Interface **DistanceExpression** specifies _distance expressions_, which allows for defining _distances over evolution sequences_. The intuition is that distance expressions are constructed in a compositional way by means of suitable operators, and there is a class implementing the interface for each of those operators.

* Class **AtomicDistanceExpression** implements a distance expression parametric with respect to a _penalty function_ assigning a real number to each system configuration and a _ground distance_ over real. The distance applies to two distributions of configurations reached _at the same computation step_ and computes the _Wasserstein lifting_ of the ground distance over the distributions of reals obtained by applying the penalty functions to the configurations.


* Class **AtomicDistanceExpressionLeq** differs from **AtomicDistanceExpression** since in this case the ground distance between two reals is not a parameter, it is the maximum between zero and the difference between the second real and the first one. Therefore, by applying the distance to two distributions of configurations one obtain the _Wasserstein hemimetric_ between the distributions of reals derived from the second distribution of configurations and that derived from the first one.

* Class **AtomicDistanceExpressionGeq** differs from **AtomicDistanceExpressionLeq** since the ground distance between two reals is obtained by inverting the role of those two numbers. As a consequence, by applying the distance to two distributions of configurations one obtain the _Wasserstein hemimetric_ where the role of the two distributions is inverted.


* Class **MaxDistanceExpression** implements a distance expression that evaluates the maximum between two distance expressions.

* Class **MinDistanceExpression** implements a distance expression that evaluates the minimum between two distance expressions.

* Class **ConvexCombinationDistanceExpression** implements a distance expression that evaluates the convex combination of a set of distance expressions.

* Class **MaxIntervalDistanceExpression** implements a distance expression that evaluates a distance expression in all times in an interval and returns the maximum over the obtained values.
          
* Class **MinIntervalDistanceExpression** implements a distance expression that evaluates a distance expression in all times in an interval and returns the minimum over the obtained values.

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

### Classes **AtomicDistanceExpressionLeq** and **AtomicDistanceExpressionGeq**.
These classes implementing **DistanceExpression** are similar to **AtomicDistanceExpression** and, clearly, variable **distance** is not needed.



### Class **MaxDistanceExpression**.
This class implementing **DistanceExpression** has two private final variable:
* **leftExpression**, which models a distance expression.
* **rightExpression**, which models a distance expression.

Method **compute** calls **compute** over **leftExpression** and **rightExpression** and returns the maximum of the obtained results.

Method **evalCI** calls **evalCI** over **leftExpression** and **rightExpression** and returns the maximum of the obtained results, component by component.

### Class **MinDistanceExpression**
This class implementing **DistanceExpression** is analogous to **MaxDistanceExpression**.

### Class **ConvexCombinationDistanceExpression**.
This class implementing **DistanceExpression** has two private final variables:
* **weights**, which is an array of probability weights.
* **expressions**, which is an array of distance expressions.

Method **compute** calls **compute** on all distance expression in **expressions** and returns their summation, weighted according to the probability weights in **weights**.

Method **evalCI** calls **evalCI** on all distance expression in **expressions** and returns their summation, weighted according to the probability weights in **weights**, component by component.

### Class **MaxIntervalDistanceExpression** 
This class implementing **DistanceExpression** has three private final variables:
* **from**, which is the left bound of the time interval.
* **to**, which is the right bound of the time interval.
* **expression**, which is the distance expression that will be evaluated in all times in the interval.

Method **compute** calls **compute** on distance expression **expression** for all times in the interval and returns the maximum of the obtained values.

Method **evalCI** calls **evalCI** on distance expression in **expression** for all times in the interval and returns the maximum of the obtained values, component by component.
          
### Class **MinIntervalDistanceExpression**
This class implementing **DistanceExpression** is analogous to **MaxIntervalDistanceExpression**.

### Class **UntilDistanceExpression**,
### Class **ThresholdDistanceExpression**


