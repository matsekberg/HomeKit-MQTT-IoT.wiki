## Tabs/flows

#### Sensor mapping flow

Motivation:
* Read sensor data and map to logical variables
* Store sensor data in global context available for further processing by other flows
* Creates an overview over all sensors, easy to debug

Flow:
* Create a MQTT subscription for every sensor 
* Create a function node storing the sensor data in global context in a base property _sensors_

#### logging flow

Motivation:

#### Status flow

#### Automation flow



#### DB logging flow