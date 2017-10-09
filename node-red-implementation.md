## Tabs/flows

#### Sensor mapping flow

Motivation:
* Read sensor data and map to logical variables
* Store sensor data in global context available for further processing by other flows
* Creates an overview over all sensors, easy to debug
* Log sensor data to InfluxDB

Flow:
* Create a MQTT subscription for every sensor 
* Create a function node storing the sensor data in global context in a base property _sensors_
* Create an InfluxDB out node to store sensor data

#### Status flow

?

#### Automation flow

Motivation:
* One tab/flow for each automation
* Great overview of automations
* Easy to maintain

Flow:
* Inject data from global context
* Process data and create actions in function nodes
* Publish actions on MQTT out nodes, Tellstick out nodes or whatever output nodes that are required
* Update node-red dashboard nodes

