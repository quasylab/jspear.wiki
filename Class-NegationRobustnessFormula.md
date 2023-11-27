


This class implements [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormula/).

The class has the private final variable **formula**, which models the RobTL formula that is negated.

A get method for this argument formula is provided.

Method **eval** returns the interpretation over **T** of the formula (i.e. a [RobustnessFunction\<T\>](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFunction)) by calling method **evalNegation** on the given visitor (a [RobustnessFormulaVisitor\<T\>](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormulaVisitor)).



