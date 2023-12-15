We consider an unmanned ground vehicle that has to autonomously set its acceleration in order to avoid collision with a static obstacle.
For the sake of clarity, we consider the vehicle and the obstacle as one-dimensional objects, we assume that the vehicle can move only along one direction, proceeding in line, and we consider a simple version of its control unit.

# General setting

## Description of the system

The vehicle is at `p_distance` m from the obstacle and moves towards it at a speed of `p_speed` m/s.
The speed value is detected by the controller through sensor `s_speed`.
We take into account potential measurement errors in sensor readings in the specification: these are modelled in terms of a random function that adds some (positive or negative) noise to the the physical value `p_speed`.
The vehicle can either accelerate, with a positive acceleration of `A` m/s$^2$, or brake, with a negative acceleration, whose absolute value corresponds to `B` m/s$^2$.
The controller checks regularly whether the vehicle can safely accelerate or if it has to brake, and sets the acceleration actuator `accel` accordingly.
The decision is taken every `TIMER` time steps, on the basis of both the vehicle's speed and its distance from the obstacle. 
To this end, variable `counter` is initially set to `TIMER` and the controller is woken up whenever it reaches zero.
The speed can never be negative, and when the speed becomes zero then the actuator `accel` is set to `V = 0.0`.

Besides the variables associated to physical quantities, actuators and sensors described above, we use variable `gap` for the difference between `p_distance` and the breaking distance of the vehicle incremented by parameter `SAFETY_DIST`.
If this gap is negative, the vehicle is at risk of a collision.

The control unit of the vehicle is paired with an intrusion detection system `IDS`, whose task is to detect odd or hazardous behaviours.
In case of anomalies, the `IDS` uses variable `warning` to raise a warning message and induce the controller to react.
Specifically, the `IDS` checks whether the physical distance is large enough to guarantee a safe behaviour, expressed as `p_distance > 2 * TIMER * SAFETY_DIST`; if this is not the case and the vehicle has a positive acceleration, the warning is raised, and the vehicle is required to decelerate.

## The properties we want to analyse

We study the robustness of the vehicle against cyber-physical attacks.
These are modelled by means of perturbations.

Let us consider an attack on the speed sensor of the vehicle that consists in diminishing the detected value of the speed, according to a chosen probabilistic offset, in order to induce sudden accelerations of the vehicle, thus increasing the risk of a collision with the obstacle.
Hence, we say that the system is robust against the attack if it can limit the risk of such collision.
We model the attack by means of the perturbation

$$
p_{ItSlow} = id@0; (p_{slow})^{50}
$$

where

$$
p_{slow} = slow@(\text{TIMER}-1).
$$

Perturbation $p_{ItSlow}$ has no effect on the initial step ($id@0$), then applies function $slow$, every `TIMER` steps, for a total of $50$ times.
The choice of skipping the initial step, and applying the perturbation only every `TIMER` steps, is related to the frequency at which the controller checks the value of the speed sensor.
(We recall that [perturbations](https://github.com/quasylab/jspear/wiki/Perturbations) are defined as lists of effects to be applied starting from the current step, which is identified with $0$. So, $@\text{TIMER}-1$ is a list of length `TIMER`.)
An application of function $slow$ to a data state $\mathbf{d}$ is given by the following system of equations:

$$
v \sim U(0,MAX\\_OFFSET)
$$

$$
fake\\_speed = \min ( MAX\\_SPEED, \mathbf{d}(p\\_speed) - v * \mathbf{d}(p\\_speed) )
$$

$$
\mathbf{d}(s\\_speed) = fake\\_speed
$$

$$
\mathbf{d}(gap) = \mathbf{d}(p\\_distance) - (\frac{fake\\_speed^2 + (A + B)*(A * TIMER^2 + 2 * fake\\_speed * TIMER)}{2 * B}) - SAFETY\\_DIST
$$

As a consequence, we have $\mathbf{d}(s\\_speed) < \mathbf{d}(p\\_speed)$ and an augmented value for $\mathbf{d}(gap)$.
This tricks the controller of the vehicle into accelerating (or idling) when it should brake.
Hence, attack $p\\_ItSlow$ affects the distance between the vehicle and the obstacle and, thus, the variation in time of variable `p_distance`.
To measure the effects of $p\\_ItSlow$ on the system, we can evaluate the probability of a collision to occur upon its application.
To this end, firstly we use of the penalty function 

$$
\rho\\_crash(\mathbf{d}) =
\begin{cases}
0 & \text{ if } \mathbf{d}(p\\_distance) > 0,
\\
1 & \text{ otherwise,}
\end{cases}
$$

to assign penalty $1$ to the \data states in which a collision occurred, i.e., those with $\mathbf{d}(p\\_distance)\le 0$.
Secondly, we make use of the distance expression 

$$
exp\\_crash = G^{[\tau_1,\tau_2]} <^{\rho\\_crash} 
$$

to quantify the maximal probability of a collision along the time interval $[\tau_1,\tau_2]$.
In detail:
* The atomic distance expression $<*{\rho_\text{crash}}$ lifts the ground distance on data states, computed with respect to the penalty function $\rho\\_crash$ to a distance on distributions over data states. 
* The temporal distance expression $G^{[\tau_1,\tau_2]} <^{\rho\\_crash}$ evaluates the maximum value of the distance expression $<^{\rho\\_crash}$ over the time interval $[\tau_1,\tau_2]$.
* The time bounds $\tau_1,\tau_2$ are chosen according to the other system's parameters.

Then, we express the robustness of the system against attack $p\\_ItSlow$ via the RobTL formula

$$
\varphi\\_always\\_slow = G^{[0,H]}\varphi\\_slow
$$

$$
\varphi\\_slow = \Delta(exp\\_crash, p\\_ItSlow) \le \eta\\_slow
$$

where:
* $G^{[0,H]}$ is the classic bounded always temporal operator, with $H$ the chosen time horizon.
* $\varphi\\_slow$ is an atomic RobTL formula that evaluates to $\top$ if the evaluation, at a given time step $\tau$, of the distance expression $exp\\_crash$ between a given evolution sequence $S$ and its perturbed version, obtained by applying the perturbation $p\\_ItSlow$ to $S$ at time $\tau$, is lesser or equal to the chosen threshold $\eta\\_slow$ that, in our setting, represents the maximum acceptable risk of collision.

# STARK application

## The specification

Below we report the specification of the single vehicle scenario in the STARK specification language.

```
param A = 1.0;
param B = 2.0;
param V = 0.0;
param TIMER = 5;
param INIT_SPEED = 25.0;
param MAX_SPEED = 40.0;
param INIT_DISTANCE = 10000.0;
param SAFETY_DISTANCE = 200.0;

param MAX_OFFSET_02 = 0.2;
param MAX_OFFSET_03 = 0.3;
param MAX_OFFSET_04 = 0.4;
param MAX_OFFSET_05 = 0.5;
param ETA_slow = 0.1;
param H = 300;

param OK = 0;
param DANGER = 1;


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

function eval_rd(real speed){
  return eval_bd(speed) + SAFETY_DISTANCE;
}

function crash_probability(real dist){
  if (dist > 0){
    return 0.0;
  } else {
    return 1.0;
  }
}

function slow_speed(real speed, real offs){
  return max(0.0, speed - offs);
}

function IDS_guard(boolean dist, boolean acc1, boolean acc2, boolean speed){
  return dist && (acc1 || (acc2 && speed));
}


global variables{
  real p_speed range [0,MAX_SPEED] = INIT_SPEED;
  real p_distance range [0,INIT_DISTANCE] = INIT_DISTANCE;
  real gap range [0, INIT_DISTANCE] = INIT_DISTANCE - eval_rd(INIT_SPEED);
  real offset_speed = 0.0;
  real token = 1.0;
  real s_speed range [0,MAX_SPEED] = INIT_SPEED;
  real accel range [-B,A] = V;
  int counter range [0,TIMER] = 0;
}


component Vehicle {
  variables{
    int warning = OK;
  }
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
  init Ctrl || IDS
}


environment {
    token' = R[0,1];
    counter' = counter-1;
    p_speed' = min(MAX_SPEED, max(0, p_speed + accel));
    p_distance' = p_distance - (accel/2 + p_speed);
    s_speed' = new_s_speed(p_speed,accel,token);
    if (counter-1 == 0) {
        gap' = p_distance - (accel/2 + new_s_speed(p_speed,accel,token)) - eval_rd(new_s_speed(p_speed,accel,token));
    }
}


penalty rho_crash = crash_probability(p_distance)


distance exp_crash = \G[250,300] < rho_crash;


perturbation p_slow_02 = [s_speed <- slow_speed(s_speed,offset_speed),
                       gap <- p_distance - eval_rd(slow_speed(s_speed,offset_speed)),
                       offset_speed <- p_speed * MAX_OFFSET_02 * R[0,1]]@(TIMER-1);

perturbation p_ItSlow_02 = ([offset_speed <- p_speed * MAX_OFFSET_02 * R[0,1]]@0); (p_slow_02)^50;


perturbation p_slow_03 = [s_speed <- slow_speed(s_speed,offset_speed),
                       gap <- p_distance - eval_rd(slow_speed(s_speed,offset_speed)),
                       offset_speed <- p_speed * MAX_OFFSET_03 * R[0,1]]@(TIMER-1);

perturbation p_ItSlow_03 = ([offset_speed <- p_speed * MAX_OFFSET_03 * R[0,1]]@0); (p_slow_03)^50;

perturbation p_slow_04 = [s_speed <- slow_speed(s_speed,offset_speed),
                       gap <- p_distance - eval_rd(slow_speed(s_speed,offset_speed)),
                       offset_speed <- p_speed * MAX_OFFSET_04 * R[0,1]]@(TIMER-1);

perturbation p_ItSlow_04 = ([offset_speed <- p_speed * MAX_OFFSET_04 * R[0,1]]@0); (p_slow_04)^50;

perturbation p_slow_05 = [s_speed <- slow_speed(s_speed,offset_speed),
                       gap <- p_distance - eval_rd(slow_speed(s_speed,offset_speed)),
                       offset_speed <- p_speed * MAX_OFFSET_05 * R[0,1]]@(TIMER-1);

perturbation p_ItSlow_05 = ([offset_speed <- p_speed * MAX_OFFSET_05 * R[0,1]]@0); (p_slow_05)^50;


formula phi_slow_02 = \D[exp_crash,p_ItSlow_02] <= ETA_slow;

formula phi_slow_03 = \D[exp_crash,p_ItSlow_03] <= ETA_slow;

formula phi_slow_04 = \D[exp_crash,p_ItSlow_04] <= ETA_slow;

formula phi_slow_05 = \D[exp_crash,p_ItSlow_05] <= ETA_slow;

formula always_slow_02 = \G[0,H] phi_slow_02;

formula always_slow_03 = \G[0,H] phi_slow_03;

formula always_slow_04 = \G[0,H] phi_slow_04;

formula always_slow_05 = \G[0,H] phi_slow_05;
```


## The script for tests

Below we report a script that can be used to run some tests on the described scenario.

```
cd "examples/single_vehicle"

load "single_vehicle.jspec"

set m = 50
set z = 1.96
set size = 100
set scale = 10


compute exp_crash after p_ItSlow_05 at 0 at 0
print


check boolean phi_slow_03 from 0 to 310 every 10
save in "phi_slow_03_test_boolean"

check threevalued phi_slow_03 from 0 to 310 every 10
save in "phi_slow_03_test_3val"


check boolean phi_slow_04 from 0 to 310 every 10
save in "phi_slow_04_test_boolean"

check threevalued phi_slow_04 from 0 to 310 every 10
save in "phi_slow_04_test_3val"


check boolean phi_slow_05 from 0 to 310 every 10
save in "phi_slow_05_test_boolean"

check threevalued phi_slow_05 from 0 to 310 every 10
save in "phi_slow_05_test_3val"


check threevalued always_slow_04 at 0
print

check threevalued always_slow_05 at 0
print
```

After running the script, or executing the all the commands, to generate the plots with the generated .csv files, you can run the Python script `single_vehicle_plots.py` available in the folder "cli/build/install/stark/examples/single_vehicle".

