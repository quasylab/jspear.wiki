
This class implements [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula/)

The class has three private final variables:
* **formula**, which models the RobTL formula that must be satisfied in all instants of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formula and the bounds of the interval are provided.

Method **eval** returns the interpretation of the formula by calling method **evalAlways** on the given visitor.


