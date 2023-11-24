This record has two variables:
* **effect**, which is the list of updates (i.e. a list of [DataStateUpdate](https://github.com/quasylab/jspear/wiki/data-State-Update/)) that are applied on the data state at present computation step. 
* **next**, which is the new controller that will run at next computation step.  
 
This record offers the following public methods:
* **isCompleted**, which returns if the controller of this effect is not null.
* **apply**, which returns a new effect obtained from this by applying on the new controller an unary operator given as parameter.
* **parallel**, which returns a new effect obtained as the parallel application of this effect and the effect given as parameter.
* **applyBefore**, which returns a new effect obtained from this by concatenating the updates with a list of updates given as parameter.
* **applyAfter**, which returns this effect, if it has a controller, or an effect given as parameter and modified by concatenating to its updates the updates of this, otherwise.
