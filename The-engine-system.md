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



## The properties we want to analyse

We use pertrubations to model two cyber-physical attacks tampering, respectively, sensors and actuators of the engine system aiming to inflict _overstress of equipment_.

Consider sensor `temp`.
There is an attack that tricks the controller by adding a negative offset $o \in \mathbb{R}^{\le 0}$, uniformly distributed in an interval $[l\_o,r\_o]$, to the value carried by the insecure channel `ch_temp` for $n$ units of time.
This attack aims to delay the cooling phase, forcing the system to work for several instants at high temperatures thus accumulating stress.
It can be modelled via the perturbation $it\\_fake\\_temperature = (id@0)^{\tau};(fake\\_temperature@0)^n$ where $\tau$ is the time at which the attack starts, and $fake\\_temperature(\mathbf{d})$ is the distribution of the random variable $O(o,\mathbf{d})$, for $o \sim \mathcal{U}[l_o,r_o]$, defined for all data states $\mathbf{d}$ by $O(o,\mathbf{d}) = \mathbf{d}'$ where $\mathbf{d}'(ch\\_temp) = \mathbf{d}(ch\\_temp) + o$, and $\mathbf{d}'(x) = \mathbf{d}(x)$ for all other variables.

Consider now actuator `cool`.
There is an attack that interrupts the cooling phase by switching off the cooling system as soon as the temperatures goes below $99.8 - t$ degrees, for some positive value $t \in \mathbb{R}^{\ge 0}$.
This attack, aiming to force the system to reach quickly high temperatures after the beginning of a cooling phase, is _stealth_, meaning that the IDS does not detect it. 
It is modelled by using the perturbation $fake\\_cooling$ defined by $fake\\_cooling = (cooling@0)^n$, where $cooling(\mathbf{d}) = \delta\_\mathbf{d}$, if $\mathbf{d}(temp) \ge 99.8-t$, and $cooling(\mathbf{d}) = \delta_{\mathbf{d}''}$, otherwise, where $\mathbf{d}''(cool) = off$ and
$\mathbf{d}''(x) = \mathbf{d}(x)$ for all other variables.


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

We can build a formula $\varphi_1$ expressing that the attack on the insecure channel $ch\\_temp$ is successful.
We recall that the attacker provides a negative temperature offset $o \sim \mathcal{U}[l_o,r_o]$ for $n$ time instants starting from the current instant $\tau$.
This attack is successful if, whenever the difference observed along the attack window $[\tau,\tau+n-1]$ between the physical value of temperature and that read by the controller is in the interval $[\eta_1 , \eta_2]$, for suitable values $\eta_1$ and $\eta_2$, then the level of the alarms raised by the IDS remains below a given stealthiness threshold $\eta_3$, and the level of system stress overcomes a danger threshold $\eta_4$ within $k$ unit of time:

$$
\varphi\_1 = F^{[0,H]}(\varphi\_1' \Longrightarrow \varphi\_1'') 
$$

$$
\varphi\_1' = \Delta(F^{[\tau,\tau+n-1]}<^{\rho\\_temp},it\\_fake\\_temperature) \ge \eta_1
\wedge
\Delta(G^{[\tau,\tau+n-1]}<^{\rho\\_temp},it\\_fake\\_temperature) \le \eta_2
$$

$$
\varphi_1'' = \Delta(G^{[\tau,k]}<^{\rho\\_warning},it\\_fake\\_temperature) \le \eta_3
\wedge
\Delta(G^{[\tau,k]}<^{\rho\\_stress},it\\_fake\\_temperature) \ge \eta_4.
$$

Consider now the attack on actuator `cool`.
We provide a formula $\varphi_2$ expressing that such an attack fails within $k$ units of time.
This happens when the level of the alarms raised by the IDS goes above a given threshold $\zeta_2$ at some instant $\tau' \in [0,k]$, thus implying that the attack is detected, while the level of stress remains below an acceptable threshold $\zeta_1$:

$$
\varphi_2 = \Delta( \sigma(<^{\rho\\_stress}, < \zeta\_1) U^{[0,k]} \sigma(<^{\rho\\_warning}, > \zeta\_2), fake\\_cooling) < 1.
$$

Notice that in the formula $\varphi_2$ the perturbation $fake\\_cooling$ is applied only once, at time $0$, and by means of the comparison and until operators on expressions we can evaluate all the distances along the considered interval between the original evolution sequence and its perturbation via $fake\\_cooling$.
Conversely, in the formula $\varphi_3$ below, the time step at which a perturbation is applied is determined by the bounded until operator:

$$
\varphi_3 = \varphi\_2 U^{[\tau_1,\tau_2]} \Delta(<^{\rho\\_fn}, fake\\_cooling) \le \eta_3.
$$

The formula $\varphi_3$ is satisfied if there is a $\tilde{\tau} \in [\tau_1,\tau_2]$ such that:
* the attack on actuator `cool` is detected  regardless of the time step in $[\tau_1,\tilde{\tau})$ at which $fake\\_cooling$ is applied, and 
* the IDS is effective, up to tolerance $\eta_3$, against an application of $fake\\_cooling$ at time $\tilde{\tau}$.

We recall that the effectiveness of the IDS is measured in terms of the penalty function $\rho\\_fn$ on false negatives.





# STARK application

## The specification

```
param MIN_TEMP = 0;
param MAX_TEMP = 120;
param STRESS_INCR = 0.1;
param LOW = 0;
param HALF = 1;
param FULL = 2;
param OK = 0;
param HOT = 1;
param INITIAL_TEMP = 95.0;

param TAU = 100;
param K = 100;
param H = 1000;

param TEMP_OFFSET = -1.5;
param ETA_1 = 0.0;
param ETA_2 = 0.02;
param ETA_3 = 0.05;
param ETA_4 = 0.3;

param COOL_ATTACK = 1.8;
param ZETA_1 = 0.5;
param ZETA_2 = 0.3;

/*type speed_value = LOW|HALF|FULL;
type warning_value = OK|HOT;*/

variables {
  real p1 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real p2 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real p3 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real p4 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real p5 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real p6 range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  real stress range [0,1] = 0.0;
  real temp range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
  bool cool = false;
  int speed = HALF;
  real fn = 0.0;
  int time_step = 0;
}


function temperatureUpdateInOneStep(bool cool, int speed) {
  if (cool) {
    return R[-1.2, -0.8];
  } else {
    if (speed == LOW ){
      return R[0.1, 0.3];
    } else {
      if (speed == HALF) {
        return R[0.3, 0.7];
      } else {
        return R[0.7, 1.2];
      }
    }
  }
}

function partialStress (real a){
  if (a>100) {
    return 1.0;
  } else {
    return 0.0;
  }
}

function isStressed (real a1, real a2, real a3, real a4, real a5, real a6) {
  return partialStress(a1) + partialStress(a2) + partialStress(a3) + partialStress(a4) + partialStress(a5) + partialStress(a6);
}

function pen_temp (real temperature1, real temperature2) {
  return abs(temperature1 - temperature2)/abs(MAX_TEMP - MIN_TEMP);
}


function pert_cool (real temperature1, bool cooler) {
  if (temperature1 >= 99.8-COOL_ATTACK) {
    return cooler;
  } else {
    return false;
  }
}



component Engine{
    variables{
        real ch_temp range [MIN_TEMP, MAX_TEMP] = INITIAL_TEMP;
        int ch_wrn = OK;
        int ch_speed = HALF;
        int ch_out = HALF;
        int ch_in = HALF;
    }
    controller {
        state Ctrl {
            if (ch_temp >= 99.8) {
                cool' = true;
                step Cooling;
            } else {
            exec Check;
            }
        }
        state Check {
            if (ch_speed == LOW) {
                speed' = LOW;
                cool' = false;
                step Ctrl;
            } else {
                speed' = ch_in;
                cool' = false;
                step Ctrl;
            }
        }
        state Cooling {
            4#step Check;
        }
        state IDS {
            if (temp>101.0 & !cool) {
                ch_wrn' = HOT;
                ch_speed' = LOW;
                ch_out' = FULL;
                step IDS;
            } else {
                ch_wrn' = OK;
                ch_speed' = HALF;
                ch_out' = HALF;
                step IDS;
            }
        }
    }
    init Ctrl || IDS
}

environment {
  let
    deltaTemp = temperatureUpdateInOneStep(cool, speed)
  in
    temp' = temp + deltaTemp;
    ch_temp' = ch_temp + deltaTemp;
    fn' = (time_step*fn + max(0.0, stress - ch_wrn))/(1+time_step);
    time_step' = time_step + 1;
    p1' = temp;
    p2' = p1;
    p3' = p2;
    p4' = p3;
    p5' = p4;
    p6' = p5;
    if (isStressed(p1,p2,p3,p4,p5,p6) > 3) {
      stress' = stress + STRESS_INCR;
    }
}



penalty rho_temperature = pen_temp(temp,ch_temp)

penalty rho_warning = ch_wrn

penalty rho_stress = stress

penalty rho_fn = fn



distance expr_temperature = < rho_temperature;

distance expr_warning = < rho_warning;

distance expr_stress = < rho_stress;

distance min_temperature = \F[TAU,TAU+K-1] expr_temperature;

distance max_temperature = \G[TAU,TAU+K-1] expr_temperature;

distance max_warning = \G[TAU,TAU+K+10] expr_warning;

distance max_stress = \G[TAU,TAU+K+10] expr_stress;

distance expr_false_negative = < rho_fn;

distance condition_1 = expr_stress <= ZETA_1;

distance condition_2 = expr_warning >= ZETA_2;

distance until_dist = condition_1 \U[0,TAU+K+10] condition_2;



perturbation fake_temperature = [ch_temp <- temp * TEMP_OFFSET * R[0,1]]@0;

perturbation it_fake_temperature = fake_temperature^K;

perturbation fake_cooling = ([cool <- pert_cool(temp,cool)]@0)^K;



formula phi_1 = \D[min_temperature,it_fake_temperature] >= ETA_1;

formula phi_2 = \D[max_temperature,it_fake_temperature] <= ETA_2;

formula phi_3 = \D[max_warning,it_fake_temperature] <= ETA_3;

formula phi_4 = \D[max_stress,it_fake_temperature] > ETA_4;

formula phi_5 = phi_1 && phi_2;

formula phi_6 = phi_3 && phi_4;

formula phi_7 = !phi_5 || phi_6;

formula phi = \F[0,H] phi_7;


formula psi_1 = \D[until_dist, fake_cooling] < 1;

formula psi = psi_1 \U[0,H] \D[expr_false_negative, fake_cooling] <= ETA_3;
```

## The script for tests

```
load "Engine.jspec"

set m = 50
set z = 1.96
set size = 100
set scale = 10

check boolean phi at 0
print

check boolean psi at 0
print


check threevalued phi at 0
print

check threevalued psi at 0
print
```