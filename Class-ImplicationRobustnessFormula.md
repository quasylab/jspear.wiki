


This class implements [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula/_edit)

The class has the private final variables **leftFormula** and **rightFormula**, which model the two RobTL formulae to which implication is applied.
Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation of the formula by calling method **evalImplication** on the given visitor.


