We use distance expression to quantify the differences between evolution sequences.
For their declaration we use the string `distance` followed by the chosen ID `dist_ID` and a distance expression `dist_exp`

```
distance dist_ID = dist_exp;
```

The expressions are defined according to the [language](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#distance-expressions) we introduced for them:

* _Atomic distance expressions_ are of the form 
```
< pen_ID
``` 
and 
```
> pen_ID
```
where `pen_ID` is the identifier of a penalty function previously specified.
Intuitively, the penalty function is firstly applied to the data states in the distributions that are reached at the same computation step by the two evolution sequences that are compared, thus giving a distribution over reals. 
Then, the former atomic expression gives the asymmetric Wasserstein distance between the first and the second distribution over reals, the latter swaps the order of the two distributions.

* The _eventually_ operator 
```
\F[from,to] dist_exp
```
computes the minimum of the distance expression `dist_exp` over the time interval `[from,to]`.

* The _always_ operator 
```
\G[from,to] dist_exp
```
computes the maximum of the distance expression `dist_exp` over the time interval `[from,to]`.

* The _until_ operator 
```
dist_exp \U[from,to] dist_exp
```
allows us to specify distances as follows: for each time step $t$ in the interval `[from,to]` we compute the maximum between the evaluation of the second distance expression at time $t$ and the maximum value assumed by the first distance expression over the interval `[from,t)`, and then take the minimum of these evaluations.


* The _min_ operator
```
min (dist_exp, dist_exp)
```
the _max_ operator
```
max (dist_exp, dist_exp)
```
and the _convex combination_ operator
```
exp * dist_exp (+ exp * dist_exp)*
```
allow us to compute the corresponding mathematical functions over distance expressions.
The `exp` in the convex combinations are the expressions that we use to compute the values of the weights of the combination.

* The _comparison_ operator
```
dist_exp op exp
``` 
uses a distance expression `dist_exp`, a relation operator `op` among `{<,<=,>=,>}, and a real valued expression `exp`.
It allows for comparing the evaluation of a distance expression with a threshold value.


Besides the operators from the [language](https://github.com/quasylab/jspear/wiki/the-theory-behind-the-tool#distance-expressions), distance expressions can also be defined as:

* A distance expression _identifier_
```
dist_ID = ID
```
* A _bracket_ distance expression
```
(dist_exp)
```

As an example, we report the specification of the distance expression used in the [single vehicle scenario](https://github.com/quasylab/jspear/wiki/the-single-vehicle-scenario):

```
distance exp_crash = \G[250,300] < rho_crash;
```

Here, the always operator is applied to the atomic expression `< rho_crash`, defined in terms of the [penalty](https://github.com/quasylab/jspear/wiki/Penalties) `rho_crash`, that computes the collision probability at a given time step.

