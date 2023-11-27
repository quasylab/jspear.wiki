Penalty functions assign a real value in $[0,1]$ to a given data state. 
This value expresses how far the values of the variables in that data state are from their desired ones. 
In the STARK specification language, penalty functions are specified by means of `penalties`.
To declare them, we use the string `penalty` followed by the chosen ID `penalty_ID` and the expression `exp` used to evaluate the value of the penalty function.

```
penalty penalty_ID = exp
```

We remark that the declaration of a penalty is not closed by a `;`.

As an example, we report the specification of the penalty function for the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
...

function crash_probability(real dist){        /* function declared at the beginning of the specification */
  if (dist > 0){
    return 0.0;
  } else {
    return 1.0;
  }
}

...

penalty rho_crash = crash_probability(p_distance)  /* specification of the penalty function rho_crash */
```
