


This class implements [Controller](https://github.com/quasylab/jspear/wiki/Controller/). 
The class has two private final instance variables:
* **steps**, which implements the countdown as a random function from data states to integers.
* **nextController**, which is the controller that starts when the countdown is zero.

Method **next** first applies function **steps** to the current data state. 
If the result is positive, then the method returns an effect consisting of the empty list of updates and a new **StepController** that differs from this since the function **step** returns the same result returned by function **step** of this minus one.
Otherwise, the method returns the effect consisting of the empty list of updates and **nextController**.

