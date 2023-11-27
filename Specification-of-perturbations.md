To declare perturbations, we use the string `perturbation` followed by the chosen ID `pert_ID` and a perturbation expression `pert_exp`

```
perturbation pert_ID = pert_exp;
```

which describes how the state's variables are perturbed over time.
Perturbation expressions are defined using the operators from the [language](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#perturbations) that we introduced for perturbations:

* The _nil_ perturbation 
```
nil 
```
has no effects on data states.

* The _atomic_ perturbation is of the form 
```
[assignments_list]@exp
```
where the list of assignments consists of declarations of the form 
```
var_ID <- exp (, var_ID <- exp)*
``` 
assigning the value computed by means of expression `exp` to the variable `var_ID`; and `@exp` expresses how many computation steps must pass before the assignments are applied.

* The _sequential_ perturbation 
```
pert_exp ; pert_exp
```
allows for applying two perturbations one after the other.

* The _iterated_ perturbation 
```
pert_exp^exp
```
allows for applying a perturbation `pert_exp` for a given number of times determined by expression `exp`.

Besides, perturbation expressions can be defined also as:
* a perturbation _identifier_
```
pert_ID = ID
```
* a _bracket_ expression
```
(pert_exp)
```

As an example, we report the specification of two perturbations introduced in the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
perturbation p_slow_03 = [s_speed <- slow_speed(s_speed,offset_speed),
                          gap <- p_distance - eval_rd(slow_speed(s_speed,offset_speed)),
                          offset_speed <- p_speed * MAX_OFFSET_03 * R[0,1]]@(TIMER-1); 

perturbation p_ItSlow_03 = [offset_speed <- p_speed * MAX_OFFSET_03 * R[0,1]]@0;   
                           (p_slow_03)^50;
```
