# Controller Design & Diagram

### 3.1. Phase controller (lower-level actuator controller)

The different gaits are obtained by varying the **phase** between the legs, thus alternating the stance and swing phases between them. Therefore, it is of extreme importance to control the phase in each leg and keep it constant while executing a certain gait. The figure below shows the main phase control loop for each leg. The controller acts in a way such that it checks the difference phase between the CPG signal and the actual position reached by the motor. Up to a threshold error value, it compensates the error by adding/substracting. If the error is too big, then the controller stops the robot motion and sets all motors to home position, so that it can start walking again.

![phase controller](https://github.com/CVH95/Shangai/blob/master/other/diagrams/control.png)

### 3.2. Neural Controller (higher-level controller)

"Behavior control." Changes in gait, direction... provides learning and adaptation to new surfaces, inclination... The neural controller is divided into two blocks: the modular controller, which manages the direction and the gait, and the learning and memory controller, used to provide a higher level understanding of the environment and enforce adaptation of the locomotion to it.

#### 3.2.1. Modular Controller:

Bio-inspired locomotion control design. MNC corresponds to the CPG-based open-loop control, which retrieves omnidirectional walking with multiple gaits (leg motion pattern). Basic schema of a modular controller:

The modular controller has 5 controlling inputs. The first input **i1**, is the all-joint inhibition. Input **i2** controls the inhibition of FTi joints (knee, 3rd-joint in the leg). Input **i3**, directed into the PSN network, control the sideways (right and left) walking behavior. Finally, inputs **i4** and **i5**, the ones going into the VRN networks, are used to control the turning, forward and backward walking behaviors. Basic robot commands in terms of the inputs:

|Action    |i1    |i2    |i3    |i4    |i5    |
|----------|:----:|:----:|:----:|:----:|:----:|
|Forward   |0     |1     |0     |-1    |-1    |
|Backwards |0     |1     |0     |1     |1     |
|Turn right|0     |1     |0     |-1    |1     |
|Turn left |0     |1     |0     |1     |-1    |

The complete network diagram of the modular neural controller:

![modular controller](https://github.com/CVH95/Shangai/blob/master/other/diagrams/modular.png)

#### 3.2.2. Learning and Memory Controller:

The overall schema of the control + memory learning process of a bio-inspired walking robot. This part is not implemented in the project.

![memory and learning](https://github.com/CVH95/Shangai/blob/master/other/diagrams/general.png)