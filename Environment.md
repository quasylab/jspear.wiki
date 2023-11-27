To specify the behaviour of the environment, we use the `environment` declaration of the form

```
environment{
   environmentCommand*
}
```

This consists of a set of equations describing the evolution of the values of variables within two time steps.
Specifically, the updates made by the `environment` in the current step will take effect at the beginning of the next time step.
This means that the `controller` will use the updated values for its computations.
An `environmentCommand` can be one of the following:

* An assignment, of the form
```
var_ID' = exp;
```
stating that the variable identified by `var_ID` will assume the value corresponding to the evaluation of the expression `exp`.

* A let assignment, of the form
```
let
   var_ID = exp
(and var_ID_k = exp_k)*
in {
   ...
}
```
that allows us to introduce one or more local variables that can be useful in the computation.

* An if-then-else construct, of the form
```
if (exp) {
   ...
} else {
   ...
}
```
where `exp` is an expression used to evaluate the guard, and the bodies of the _then_ and _else_ branches are defined in terms of an `environmentCommand`.

* A block, of the form
```
{
environmentCommand*
}
```

As an example we report the environment declaration of the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
environment{
  let    
    travel = max(0.0, accel/2 + p_speed)
  and
    token = R[0,1]
  and 
    new_sens_speed = new_s_speed(p_speed, accel, token)
  in
    counter' = counter - 1;
    p_speed' = new_speed(p_speed, accel);
    p_dist' = p_dist - travel;
    if (counter - 1 == 0) {
      s_speed' = new_sens_speed;
      braking_dist' = eval_bd(new_sens_speed);
      gap = p_dist - travel - eval_rd(new_sens_speed);
    }
}
```
