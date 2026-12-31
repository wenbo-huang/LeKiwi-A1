## Servo Debugging Tool User Guide

This project uses FEETECH ST3215 servos. The official debugging software provided by FEETECH, FTServo Debug (FD for short), can be used to set and modify servo parameters.

### Step-by-step Demonstration:

1. Connect the daisy-chained servo communication cable to the serial bus driver board. The driver board requires an external 12V 3-5A power supply (depending on the model). Connect the USB cable to a computer and open the FD host software for debugging.

![0](.\images\0.png)

2. After connecting the driver board to the computer, select the port number in the communication settings. The port number is the COM port assigned to the USB-to-serial module on the computer.

![1](.\images\1.png)

3. The default baud rate of the ST3215 servo is 1 000 000. After searching for and selecting the corresponding servo, its baud rate parameter can be modified.

![2](.\images\2.png)

4. The communication timeout can be configured in milliseconds (ms). Its purpose is:

- After the software sends a command to the servo, if no response is received from the servo within the configured time, the software determines that a "communication timeout" has occurred and displays a "Communication timeout" status message in the interface.

- It prevents the software from waiting indefinitely for a servo response, avoiding program freezes. If the servo communication distance is long, the baud rate is low, or the connection is unstable, increase this value appropriately (e.g., 50 or 100) to improve the communication success rate.

![3](.\images\3.png)

5. After confirming the settings above, click the Open button, then click the Search button.

**Role of the "Open" button**: Opens the computer's serial port and establishes the physical communication channel between the computer and the servo. Only after the serial port is opened can the software send commands to the servo and receive feedback from it.

**Role of "Servo Search"**: With the serial port already open, sends query commands to all servos on the bus to identify the servo devices present on the bus.

![4](.\images\4.png)

6. Wait while the servo IDs are being found. Once the search is complete, click Stop to end the search.

![5](.\images\5.png)

7. Drag the slider; the servo rotates physically, and the grid view displays real-time servo data. You can adjust parameters such as acceleration and torque below to change the servo rotation speed.

![6](.\images\6.png)

8. Click the Programming button at the top of the page to view and tune servo parameters. Detailed parameter values in the list below can be modified.

![7](.\images\7.png)

9. Select the "Servo ID" column to configure the ID. After selection, enter the desired ID number in the ID box at the bottom right of the page, then click Save to store the parameters.

![8](.\images\8.png)



## Servo ID Assignment Order:

#### Arm Servos:

(IDs 1-6 from the base to the gripper)

![9](.\images\9.png)

#### Chassis Servos:

(IDs 7-9 in counterclockwise order)

![10](.\images\10.jpg)
