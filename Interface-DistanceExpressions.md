
This interface has two main methods:
* **compute**, which returns the evaluation of the distance between two given evolution sequences at a given computation step.
* **evalCI**, which, besides making the same calculation of **compute**, computes also the related confidence interval by means of the bootstrap method with respect to a given number of repetitions and a given coverage probability.

All classes implementing the interface define these methods inductively with respect to the structure of distance expressions. 

The interface defines also two default versions of **compute** that, by exploiting the method **compute** described above, return an array with the evaluation of the distance between two given evolution sequences in all instants in a given interval.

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

### Class **UntilDistanceExpression**.
This class implementing **DistanceExpression** has four private final variables:
* **leftExpression**, which is the distance expression having the role of first argument of until operator.
* **from**, which is the left bound of the time interval.
* **to**, which is the right bound of the time interval.
* **rightExpression**, which is the distance expression having the role of second argument of until operator.

Method **compute** returns the minimum, over all times _t_ in the interval, of the maximum between the evaluation of **rightExpression** in _t_ and the maximum of the evaluation of **rightExpression** in interval [**from** , _t_).

Method **evalCI** returns the minimum, component by component, over all times _t_ in the interval, of the maximum between the evaluation of **rightExpression** in _t_ and the maximum of the evaluation of **rightExpression** in interval [**from** , _t_).

### Class **ThresholdDistanceExpression**
This class implementing **DistanceExpression** has three private final variables:
* **threshold**, which is a real value modelling the threshold.
* **relop**, which is a relational operator over reals.
* **expression**, which is the distance expression whose evaluation has to be compared with the threshold.

Method **compute** calls **compute** on **expression** and returns either 1.0, if the comparison of the obtained result with **threshold** according to **relop** is true, or 0.0, otherwise.

Method **evalCI** calls **evalCI** on **expression** to evaluate the body expression and to compute the related confidence interval. Then, the result of the evaluation of the body expression is compared with the threshold **threshold** by applying operator **relop**.
If the comparison is positive, then the overall result is set to 1.0, otherwise, it is set to 0.0.
If the threshold **threshold** is within the confidence interval of the body expression, then the confidence interval computed by the method is the largest possible one, namely [0.0 , 1.0].
Otherwise it is the one-point interval having as bounds the result of the evaluation. 
