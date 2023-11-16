Cyber-Physical Systems (CPSs) are characterised by the interaction of various _agents_ operating in a highly changing and, sometimes, unpredictable _environment_.
For instance, the dynamic physical environmental processes can only be approximated in order to become computationally tractable; some agents may appear, disappear, or become temporarily unavailable, thus causing faults or conflicts; sensors readings may be affected by measurement errors and approximations; etc.
This means that the behaviour of the agents in a CPS is inherently subject to uncertainty and perturbations.
On top of that, there is a class of security threats which is unique to CPSs, namely cyber-physical attacks: for instance, an attacker can induce a series of perturbations in the sensed data in order to entail unexpected, hazardous, behaviour of the system.
It is therefore fundamental to develop formal tools allowing us to specify and analyse the behaviour of a CPS-like system, as well as to verify whether it is _robust against perturbations_, i.e., whether the system is able to function correctly even in the presence of perturbations.

We have introduced STARK with this exact purpose.

The core of STARK is constituted by the [_evolution sequence model_](https://doi.org/10.46298/lmcs-19%283:2%292023) for the representation of systems behaviour, and on the [_Robustness Temporal Logic_](https://arxiv.org/abs/2212.11158) (_RobTL_) for the specification of robustness properties.



# The evolution sequence model

The basic idea behind the evolution sequence model is to model the _agents_ and the _environment_ as separate entities, and then model their interaction in terms of the changes that they induce on a shared _data space_ **D**, containing the values assumed by the _parameters_ and _variables_ necessary to represent the considered system.
We call **system configuration** the triple consisting of the set of internal states of the agents, the set of functions constituting the environment, and the current state of the data space, called **data state** and represented by a mapping **d** from variables to values.

At each step, the agents and the environment induce some changes on the data state providing thus a new data state at the next step.
Those modifications are also subject to the presence of uncertainties, meaning that it is not always possible to determine exactly the values assumed by data at the next step.
Hence, we model the changes induced at each step as a probability measure on the attainable data states.

The behaviour of the system is then entirely expressed by its **evolution sequence**, i.e., the sequence of probability measures over the data states obtained at each step.
In other words, the evolution sequence is the discrete-time version of the cylinder of _all possible trajectories_ of the system.


### Modelling the data space

We define the data space by means of a _finite_ set $\mathrm{Var}$ of variables representing environmental conditions, values perceived by sensors, and the state of actuators.
Without loosing generality, we can assume that each variable $x$ takes values over some domain $D_x$ that is either a finite set, or a compact subset of $\mathbb{R}$.
Moreover, as the set of variables is finite, we can always assume it to be ordered.

Elements in a data space are then $n$-ples of the form $(v_1,\dots,v_n)$, with $v_i \in D_{x_i}$, which can be also identified by means of functions $\mathbf{d} \colon \mathrm{Var} \to \mathbb{R}$ from variables to values, with $\mathbf{d}(x) \in D_x$ for all $x \in \mathrm{Var}$. 
Each function $\mathbf{d}$ identifies a particular configuration of the data in the data space, and it is thus called a **data state**.


### Modelling the agents

We introduce a simple process calculus allowing us to specify the behaviour of agents that interact with a data state in a given environment.

$P ::= (e <- x).P_1 \text{ } | \text{ } \text{ if } [e] P_1 \text{ else } P_2 \text{ } | \text{ } \sum_{i \in I} r_i \cdot P_i \text{ } | \text{ } P_1 ||_r P_2 \text{ } | \text{ } P_1 || P_2 \text{ } | \text{ } A$

$e ::= v \in \mathbb{R} \text{ } | \text{ } x \in \mathrm{Var} \text{ } | \text{ } op_{k}(e_1,\ldots,e_k)$

where $P,P_i$ range over processes, $e,e_i$ range over expressions, $r,r_i,\ldots$ range over probability weights in $[0,1]$, $I$ is finite, $A$ ranges over process variables, and $op_k$ indicates a measurable operator $\mathbb{R}^{k}\rightarrow \mathbb{R}$.
We assume that for each process variable $A$ we have a single definition $A \stackrel{\mathit{def}}{=} P$. 
Moreover, we require that $\sum_{i \in I} r_i =1$, and that $\mathrm{var}(P_1) \cap \mathrm{var}(P_2) = \emptyset$ for any process $P_1 || P_2$, where $\mathrm{var}(P)$ is the set of variables occurring in $P$.



### Modelling the environment


### Evolution sequences



# The Robustness Temporal Logic


## Distances over evolution sequences

### Penalty functions

### Distance over distributions

### Extension to the evolution sequence


## Perturbations


## RobTL formulae


# Bibliographical references

If you want to discover more about the theoretical foundations of STARK, the following papers might be of interest to you:

* [STARK: A Software Tool for the Analysis of Robustness in the unKnown environment](https://drive.google.com/file/d/1mW1gIQLxNe-er-BmkEnB_7GxSiRXv-Y5/view?usp=share_link), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of COORDINATION 2023, Lecture Notes in Computer Science vol. 13908, pages 115-132, [https://doi.org/10.1007/978-3-031-35361-1_6](https://doi.org/10.1007/978-3-031-35361-1_6), 2023

* [A framework to measure the robustness of programs in the unpredictable environment](https://arxiv.org/abs/2111.15319), Valentina Castiglioni, Michele Loreti and Simone Tini. Logical Methods in Computer Science, vol. 19(3), [https://doi.org/10.46298/lmcs-19(3:2)2023](https://doi.org/10.46298/lmcs-19%283:2%292023), 2023.

* [RobTL: A Temporal Logic for the Robustness of Cyber-Physical Systems](https://arxiv.org/abs/2212.11158), Valentina Castiglioni, Michele Loreti, and Simone Tini, submitted to ACM Transactions on Cyber-Physical Systems.

* [DisTL: A Temporal Logic for the Analysis of the Expected Behaviour of Cyber-Physical Systems](https://drive.google.com/file/d/1SWZoBb9pBcmcOggB1xNbP4DW430i2iXW/view?usp=sharing), Valentina Castiglioni, Michele Loreti and Simone Tini. Proceedings of ICTCS 2023, Lecture Notes in Computer Science, to appear, 2023

* [How Adaptive and Reliable is your Program?](https://drive.google.com/file/d/1Lt45b-Oz2NjBbDlF55v3jpVUoKMTnMDQ/view?usp=sharing), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of FORTE 2021, Lecture Notes in Computer Science vol. 12719, pages 60-79, [https://doi.org/10.1007/978-3-030-78089-0_4](https://doi.org/10.1007/978-3-030-78089-0_4), 2021