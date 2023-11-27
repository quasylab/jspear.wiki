Constants, parameters and global variables are used to represent values in the data state that are not associated with a specific component and that are not under the direct control of an agent, the difference being that the value initially assigned to a constant or a parameter is never modified during the computation.

As they will be used by all the other elements in the SSL specification, they must be defined at the beginning of the specification.

### Constants

Constants are declared singularly, using the string `const` followed by the ID of the parameter and its initialisation.

Example:

```
const g = 9.81   /* gravitational acceleration */
```

### Parameters

Parameters are declared singularly, using the string `param` followed by the ID of the parameter and its initialisation.

Example from the [single vehicle case study](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
param INIT_SPEED = 25.0   /* initial speed of the vehicle */
param MAX_SPEED = 40.0    /* maximal speed of the vehicle */
param TIMER = 5           /* frequency of checks in time steps */
...
```

### Global variables

Global variables are declared within the `global variables` environment.
For each variable it is required to declare type, ID, and initial value.
The STARK specification language includes base types, like `int`, `real`, `bool` for, respectively, integers, reals, and Booleans, and offers the possibility to declare custom variable types. This is done by typing the string `type`, followed by the type ID and the list of values that it can assume, separated by a `|`.
For instance:

```
type IDSmsg = OK|DANGER;      /* custom type declaration for messages from the IDS in the vehicle scenario */
```

We also offer the possibility to declare the `range` of values that can be assumed by a variable. This is done by typing the string `range` followed by the range interval `[A,B]` where `A` and `B` can be both values and constants/parameters previously declared.
The following example is taken from the [single vehicle case study](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario), where `eval_bd` and `eval_rd` are auxiliary functions:

```
global variables {
   real p_speed range [0,MAX_SPEED] = INIT_SPEED_V1;     /* physical speed */
   int counter range [0,TIMER] = INIT_DIST;              /* physical distance */
   real braking_dist = eval_bd(INIT_SPEED);              /* braking distance */
   real gap = INIT_DIST - eval_rd(INIT_SPEED);           /* safe distance from obstacle */
   ...
}
```
