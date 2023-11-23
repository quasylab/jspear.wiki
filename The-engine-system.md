We consider a refrigerated engine system in which the control unit has to:
* regulate the engine speed,  
* maintain the temperature within a specific range by means of a cooling system, and 
* detect anomalies.
The first two tasks are on charge of a controller, the last one is took over by an intrusion detection system, henceforth IDS.
These two components use channels to exchange information and to communicate with other programs.

# General setting

## Description of the system

We use variable `stress` to quantify the level of equipment stress, which increases when the temperature stays too often above the threshold $100$, the idea being that the higher the stress the higher the probability of a wreckage.

At each scan cycle the agent sets local variables and actuators according to the values received from sensors, the IDS raises a warning if the status of sensors and actuators is unexpected, and the environment models the probabilistic evolution of the temperature.
We remark that the controller must use channel `ch_temp` to receive data from sensor `temp`.

We assume that the engine can cooperate with other engines (e.g., in an aircraft with a _left_ and a _right_ engine), by receiving values on channel `ch_in` and sending values on `ch_out`.
If the engine cannot work at regular, denoted by `half`, speed and must work at `slow` speed, it asks to other engines to proceed at `full` speed to compensate the lack of performance.

The penalty functions `rho_warning`, `rho_temp`, and `rho_stress`, defined, for all time steps $\tau$, by:

$$
\rho\\_warning\_\tau(\mathbf{d}) = 
\begin{cases}
1 & \text{ if } \mathbf{d}(ch\\_wrn) = hot, 
\\
0 & \text{ if } \mathbf{d}(ch\\_wrn) = ok
\end{cases}
$$

$$
\rho\\_temp\_\tau(\mathbf{d}) = \frac{|\mathbf{d}(ch\\_temp) - \mathbf{d}(temp)|}{MAX\\_TEMP - MIN\\_TEMP}
$$

$$
\rho\\_stress\_\tau(\mathbf{d}) = \mathbf{d}(stress)
$$

express, respectively, how far the level of alert raised by the IDS, the value carried by channel `ch_temp`, and the level of stress  
are from their desired value.
These coincide with the value `ok`, the value of sensor `temp`, and zero, respectively.
Penalty functions may be used also to express _false negatives_ and _false positives_, which represent the average _effectiveness_, and the average _precision_, respectively, of the `IDS` to signal through channel `ch_wrn` that the engine system is under stress.
In detail, we may add two variables, `fn` and `fp`, that quantify false negatives and false positives depending on `stress` and `ch_wrn`.
Both variables are initialised to $0$ and updated by 

$$
\mathit{fn}(\tau+1) = \frac{\tau * \mathit{fn}(\tau) + \max(0,\mathit{stress(\tau)}-\mathit{ch\\_wrn(\tau)})}{\tau+1}
$$

$$
\mathit{fp}(\tau+1) = \frac{\tau * \mathit{fp}(\tau) + \max(0,\mathit{ch\\_wrn(\tau)}-\mathit{stress}(\tau))}{\tau+1}
$$

with values `ok` and `hot` of `ch_wrn` interpreted as $0$ and $1$, respectively.
Then, false negatives and false positives are expressed by penalty functions

$$
\rho\\_\mathit{fn}\_\tau(\mathbf{d}) = \mathbf{d}(\mathit{fn})
$$

$$
\rho\\_\mathit{fp}\_\tau(\mathbf{d}) = \mathbf{d}(\mathit{fp})
$$

respectively, expressing how far false negatives and false positives are from their ideal value $0$.



## The properties we want to analyse

# STARK application

## The specification

## The script for tests