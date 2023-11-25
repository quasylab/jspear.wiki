
This class implementing [DistanceExpression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression) has two private final variables:
* **weights**, which is an array of probability weights.
* **expressions**, which is an array of distance expressions.

Method **compute** calls **compute** on all distance expression in **expressions** and returns their summation, weighted according to the probability weights in **weights**.

Method **evalCI** calls **evalCI** on all distance expression in **expressions** and returns their summation, weighted according to the probability weights in **weights**, component by component.

