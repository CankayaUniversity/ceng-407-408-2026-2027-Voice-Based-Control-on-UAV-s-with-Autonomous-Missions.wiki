## Swarm Controller

### PX4 Multicopter Controller
In our architecture, we will be use PX4 controller as a inner-loop controller. PX4 controller architecture changes by their frame selection. As we are going to use multicopter frames. Below we can see the general visualization of multicopter controller blocks.

<img alt="Px4_Multicopter_Controller_Architecture drawio" src="https://github.com/user-attachments/assets/01df994d-1bfd-48f8-aef7-5542c788f60d" />
<br><br>
In this block diagram, symbols meaning is represented below.
<br><br>

$$
\begin{array}{ll c ll}
X_{sp} \to \text{Position Setpoint}     & \qquad \qquad & q_{sp} \to \text{Angle Setpoint} \\
V_{sp} \to \text{Velocity Setpoint}     & \qquad \qquad & \Omega_{sp} \to \text{Angle Rate Setpoint} \\
A_{sp} \to \text{Acceleration Setpoint} & \qquad \qquad & \delta A_{sp} \to \text{Aileron Setpoint} \\
Yaw_{sp} \to \text{Yaw Setpoint}         & \qquad \qquad & \delta E_{sp} \to \text{Elevator Setpoint}
\end{array}
$$


## Swarm Mode Management
