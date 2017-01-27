#FirmWare of Marsfinder

##Simplified programflow:
* General loop.

![Fw flow](https://github.com/krucios/Marsfinder_FW/blob/dev/Doc/Img/FW_flow_en.png)

* 1 ISR for sending MAVLink messages like hearthbeat.


##Modules:
* AHRS. Is used for store and update rotation quaternion.
* HMC. Magnetometer sensor. Is used for getting data of magnitude vector.
* I2C. Is used for communicating with I2C peripherals.
* MAVlink. Auto-generated files for support MAVLink protocol.
* MPU6050. Is used for getting acceleration vector and angular velocities.
* ParamHolder. Global storage for essential parameters which should be visible from many parts of project.
* Time. ISRs placed here. Also this module provides 'usec()' function which is very useful.
* UART. IS used for communicating with UART peripherals.