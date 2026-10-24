## Swarm Controller
Swarm controller is the controller that responsible for controlling swarm member and ensures collision avoidance, obstacle avoidance, formation and etc. Swarm controller consecutively takes positions, velocities, accelerations of itself and other drones. With respect to these outputs and its mode, it gives control output to control drone.

In our architecture, we will be use double loop control pattern. In the inner loop, we will be using PX4's own controller. In the outer loop, we will design our own swarm controller. We selected this pattern, because attitude and thrust control of multicopters are complex field in the control theory. PX4 is already handled attitude and thrust control and we our focusing field is swarm control, not control theory. To focus much more on swarm field. We are going to utilize PX4 for attitude and thrust controlling.

### PX4 Controller Architecture
In our architecture, we will be use PX4 controller as a inner-loop controller. PX4 controller architecture changes by their frame selection. As we are going to use multicopter frames. Below we can see the general visualization of multicopter controller blocks.

<img alt="Px4_Multicopter_Controller_Architecture" src="https://github.com/user-attachments/assets/15b0a0b5-82f8-4e52-afbe-7dd0c81e6f71" />
<br><br>

$$
\begin{array}{ll c ll}
X_{sp} \to \text{Position Setpoint}      & \qquad \qquad & q_{sp} \to \text{Angle Setpoint} \\
V_{sp} \to \text{Velocity Setpoint}      & \qquad \qquad & \Omega_{sp} \to \text{Angle Rate Setpoint} \\
A_{sp} \to \text{Acceleration Setpoint}  & \qquad \qquad & \delta A_{sp} \to \text{Aileron Setpoint} \\
Yaw_{sp} \to \text{Yaw Setpoint}         & \qquad \qquad & \delta E_{sp} \to \text{Elevator Setpoint} \\
\delta R_{sp} \to \text{Rudder Setpoint} & \qquad \qquad & \delta T_{sp} \to \text{Thrust Setpoint} \\
T_{sp} \to \text{Thrust}
\end{array}
$$

#### Position Controller
The position controller of PX4 is used for the deriving velocity from position differences. To produce velocity setpoint, PX4 uses proportinal-based controller. The block diagram of the position controller can be seen below;

<p align="center">
<img width=600 alt="PX4-Multicopter-Position-Controller" src="https://github.com/user-attachments/assets/310f8df1-5630-4b62-96cc-bb3f9148e170" />
</p>

$$
\begin{array}{ll c ll}
X_{sp} \to \text{Position Setpoint}      & \qquad \qquad & X_{current} \to \text{Current Position} \\
V_{sp} \to \text{Velocity Setpoint}
\end{array}
$$

The position controller takes position differences and transform it using by proportional based controller. The controller's gains can be adjusted by below parameters;

* **MPC_XY_P:** Adjusts Horizontal P Gain.
* **MPC_Z_P:** Adjust Vertical P Gain.

The velocity that produces by controller is saturated at the end of the controller by limiter. The limiter settings can be adjusted by below parameters;

* **MPC_XY_VEL_MAX:** Adjust the maximum horizontal speed. All velocity outputs is saturated with this value.
* **MPC_XY_CRUISE:** Adjust the maximum horizontal speed on autonomous modes. If it is higher than MPC_XY_VEL_MAX, MPC_XY_VEL_MAX will be max.
* **MPC_VEL_MANUAL:** Adjust the maximum horizontal speed on manuel modes. If it is higher than MPC_XY_VEL_MAX, MPC_XY_VEL_MAX will be max.

#### Velocity Controller
The velocity controller of PX4 is used for the deriving acceleration from velocity differences. To produce velocity setpoint, PX4 uses PID-based controller. The block diagram of the position controller can be seen below;

<p align="center">
<img width=600 alt="PX4-Multicopter-Velocity-Controller drawio" src="https://github.com/user-attachments/assets/159947bd-a1be-4d8a-bc64-bdd04b341355" />
</p>

$$
\begin{array}{ll c ll}
V_{sp} \to \text{Velocity Setpoint}      & \qquad \qquad & V_{current} \to \text{Current Velocity} \\
A_{sp} \to \text{Acceleration Setpoint}
\end{array}
$$

The velocity controller takes velocity differences and transform it using by PID-based controller. The controller's gains can be adjusted by below parameters;

* **MPC_XY_VEL_P_ACC:** Adjusts Horizontal P Gain.
* **MPC_XY_VEL_I_ACC:** Adjust Horizontal I Gain.
* **MPC_XY_VEL_D_ACC:** Adjust Horizontal D Gain.
* **MPC_Z_VEL_P_ACC:** Adjust Vertical P Gain.
* **MPC_Z_VEL_I_ACC:** Adjust Vertical I Gain.
* **MPC_Z_VEL_D_ACC:** Adjust Vertical D Gain.

#### Combined Position and Velocity Controller
While combining velocity and position controller, acceleration and velocity feed-forward values are added between them. The feed-forward values are used to setting setpoint velocity controller and accelerator controller externally. The combined diagram can be shown below;

<img alt="PX4-Multicopter-Position-Velocity-Controller drawio" src="https://github.com/user-attachments/assets/48bfe019-82a3-4b37-9c90-570a1b1463da" />

#### Other Controllers
After velocity controller, PX4 has acceleration, attitude, angular rate and mixer controller. These controllers are essential but has complex control theory in it. We going to control PX4 with velocity and acceleration setpoints. Because of that other controllers architecture is not much essential for us.

## Swarm Mode Management
