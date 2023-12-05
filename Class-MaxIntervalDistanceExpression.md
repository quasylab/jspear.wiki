
This class implementing [DistanceExpression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression/) models a distance expression that evaluates a distance expression in all instants in a time interval and returns the maximum over the obtained values.

The class has three private final variables:
* **from**, which is the left bound of the time interval.
* **to**, which is the right bound of the time interval.
* **expression**, which is the distance expression that will be evaluated in all times in the interval.

Method **compute** calls **compute** on distance expression **expression** for all times in the interval and returns the maximum of the obtained values.

Method **evalCI** calls **evalCI** on distance expression in **expression** for all times in the interval and returns the maximum of the obtained values, component by component.
          
