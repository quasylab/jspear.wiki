
This class implements [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula/)

The class has four private final variables:
* **leftFormula**, which models the RobTL formula that must be satisfied in all instants until the second is.
* **rightFormula**, which models the RobTL formula that must be satisfied in an arbitrary instant of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formulae and the bounds of the interval are provided.

Method **eval** returns the interpretation of the formula by calling method **evalUntil** on the given visitor.


