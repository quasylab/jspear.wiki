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
