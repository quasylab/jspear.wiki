This class implementing [DistanceExpression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression/) has three private final variables:
* **from**, which is the left bound of the time interval.
* **to**, which is the right bound of the time interval.
* **expression**, which is the distance expression that will be evaluated in all times in the interval.

Method **compute** calls **compute** on distance expression **expression** for all times in the interval and returns the minimum of the obtained values.

Method **evalCI** calls **evalCI** on distance expression in **expression** for all times in the interval and returns the minimum of the obtained values, component by component.
          


