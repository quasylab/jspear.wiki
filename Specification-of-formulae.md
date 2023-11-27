Formulae are used to specify the RobTL requirements that we want to verify.
To declare a formula we use the string `formula` followed by the chosen ID `formula_ID` and a RobTL formula `robtlFormula`

```
formula formula_ID = robtlFormula;
```

A `robtlFormula` is defined according to the [RobTL syntax](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#the-robustness-temporal-logic):

* The formula
```
true
```

* The formula 
```
false
```

* The _atomic formula_ is of the form
```
\D[dist_ID, pert_ID] op exp
```
with `dist_ID` the identifier of a distance expression, `pert_ID` the identifier of a perturbation, `op` a relation operator chosen among `{<, <=, ==, >=, >}`, and `exp` a real-valued expression.
An atomic formula is satisfied if the nominal evolution sequence and that perturbed with `pert_ID` are at a distance, computing according to `dist_ID`, that is in relation `op` with the value obtained from the evaluation of `exp`.  

* The classic _Boolean_ operators for conjunction
```
robtlFormula && robtlFormula
```
disjunction
```
robtlFormula || robtlFormula
```
and negation
```
! robtlFormula
```

*The classic _bounded temporal_ operators _eventually_
```
\F[from,to] robtlFormula
```
_always_
```
\G[from,to] robtlFormula
```
and _unitl_
```
robtlFormula \U[from,to] robtlFormula
```


Besides the operators from the [RobTL syntax](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#the-robustness-temporal-logic), distance expressions can also be defined as a formula _identifier_
```
formula_ID = ID;
```


As an example, we report the specification of two formulae used in the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
formula phi_slow_03 = \D[exp_crash,p_ItSlow_03] <= ETA_slow;

formula always_slow_03 = \G[0,H] phi_slow_03;
```
