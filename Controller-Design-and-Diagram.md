# Controller Design & Diagram

### 3.1. Phase controller (lower-level actuator controller)

The different gaits are obtained by varying the **phase** between the legs, thus alternating the stance and swing phases between them. Therefore, it is of extreme importance to control the phase in each leg and keep it constant while executing a certain gait. The figure below shows the main phase control loop for each leg. The controller acts in a way such that it checks the difference phase between the CPG signal and the actual position reached by the motor. Up to a threshold error value, it compensates the error by adding/substracting. If the error is too big, then the controller stops the robot motion and sets all motors to home position, so that it can start walking again.

![phase controller](https://github.com/CVH95/Shangai/blob/master/other/diagrams/control.png)

### 3.2. Modular controller (higher-level controller)

"Behavior control." Changes in gait, direction... provides learning and adaptation to new surfaces, inclination... 