We offer the possibility to declare custom functions that can be used to simplify the specification.
As they will be used by all the other elements in the STARK specification, they must be defined at the beginning of the specification, immediately after the declaration of [constants and parameters](https://github.com/quasylab/jspear/wiki/Constants-parameters-and-global-variables).

To declare functions, we use the string `function` followed by the chosen ID `function_ID` and the list of arguments that the function should take as input. 
The list is delimited by round brackets, and for each element in the list one must declare the type `argument_type` and the ID `argument_ID`.
It is not required to specify the type of the output of the function.

```
function function_ID (argument_type argument_ID)* {
   ...
}
```

The body of the function is defined within curly brackets by means of:

* Let statements, for the declaration of additional local variables

```
let
   var_ID = exp
in
  ...
```

* If-then-else statements

```
if (exp) {
   ...
} else {
   ...
}
``` 

* Return statements

```
return exp;
```

We remark that the values evaluated by functions can be used within the current time step, whereas the updates made by the environment are applied at the beginning of the next step.

As an example, we report some functions used in the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
function new_s_speed (real speed, real acc, real token) {
  if (token < 0.5) {
      return min(MAX_SPEED, max(0, speed + acc + 0.3));
    } else {
      return min(MAX_SPEED, max(0, speed + acc - 0.3));
    }
}

function eval_bd(real speed){
  return (speed^2 + (A + B) * (A * TIMER^2 + 2 * speed * TIMER)) / (2 * B);
}
```


