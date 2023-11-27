Each component identifies an agent in the system. 
A component consists of a set of local `variables`, a `controller`, an initial state declaration `init`, which are declared within the `component` environment as follows:

```
component component_ID {         /* declaration of the component identified by the string component_ID */
  variables {                    /* declaration of the local variables */           
    ... 
  }
  controller {                   /* declaration of the controller */
    ...
  }
  init controllerExpression      /* declaration of the initial state defined by means of an expression over controllers */
}                                   
```


### Local variables

The declaration of local variables follows the same patters of that of [global variables](https://github.com/quasylab/jspear/wiki/Constants-paramenters-and-global-variables), the only difference being the omission of the `global` attribute at the beginning of the declaration.



### Controller

The `controller` specifies the behaviour of the agent according to the [process description language](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#modelling-the-agents) that we provided.
Formally, within a `controller` environment we have a sequence of **state declarations**, that can be thought of as the equivalent to the instantiations of process variables.

```
controller {
   state state_ID {
      controllerCommand*
   }
}
```

Each `state` declaration corresponds to a process that, depending on the values of parameters and variables, performs an atomic action, defined via a `controllerCommand`.
This results into a possible update of the values of variables (the [effects](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#effects-on-the-data-state) of the action), and a new process defining the progression of behaviour.
The updates, if present, are applied before the environment acts on variables, hence during the current time step.
A `controllerCommand` can be one of the following:

* A variable assignment, of the form
```
var_ID' = exp;
```
stating that the value of the variable identified by `var_ID` is updated (in the current time step) according to the evaluation of the expression `exp`. We also offer the possibility to declare conditional assignments by letting the conditional expression 
```
when exp
```
preceding the assignment.

* A let assignment, of the form
```
let var_ID = exp
in {
   ...
}
```
that allows us to define fresh variables inside the state declaration.

* An if-else behaviour of the form 
```
if (guard) {
   ...
} else {
   ...
}
```
where the behaviour of the _then_ and _else branches_ is specified in terms of a sequence of `controllerCommand`.

* A step action, of the form
```
exp# step state_ID;
```
used to specify that the process identified by `state_ID` will begin its execution after `exp#` time steps from the current one, where the number of steps is determined by the evaluation of the expression `exp`. If `exp#` is not specified, it takes the default value `1#`, i.e., the process corresponding to `state_ID` is executed at the next time step.

* An exec action, of the form 
```
exec state_ID;
```
used to specify that the process identified by `state_ID` starts running in the current time step.

* A block behaviour, of the form
```
{
controllerCommand*
}
```

As an example, we report the declaration of the controller from the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
controller {
   state Ctrl {
      if (s_speed > 0) {
         if (gap > 0) {
            accel' = A;
            counter' = TIMER;
            step Accelerate;
         } else {
            accel' = -B;
            counter' = TIMER;
            step Decelerate;
         }
      } else {
         accel' = V;
         counter' = TIMER;
         step Stop;
      }
   }
   state Accelerate {
      if (counter > 0) {
         step Accelerate;
      } else {
         exec Ctrl;
      }
   }
   state Decelerate {
      if (counter > 0) {
         step Decelerate;
      } else {
         exec Ctrl;
      }
   }
   state Stop {
      if (counter > 0) {
         step Stop;
      } else {
         if (warning == DANGER) {
            accel' = -B;
            counter' = TIMER;
            step Decelerate;
         } else {
            counter' = TIMER;
            step Stop;
         }
      }
   }
   state IDS {
      if (IDS_guard(p_distance <= 2*TIMER*SAFETY_DISTANCE, accel == A, accel == V, p_speed > 0.0)) {
         warning' = DANGER;
         step IDS;
      } else {
         warning' = OK;
         step IDS;
      }
   }
}
```


### Initial state declaration

The initial state of the system is declared by means of a `controllerExpression`, which can be:

* either a `state_ID`, identifying a single initial state;

* or a parallel composition of `controllerExpressions`:
```
controllerExpression || controllerExpression
```
As an example, in the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario) the initial state was given by
```
init Ctrl || IDS
```