## General

This is my documentaion on the philosophy and specification of how I use MQTT in my home automation and Github projects.

MQTT-messages are interchanged on MQTT-topics between multiple devices, one of the devices is usually a controller and the other being one of the other device types like MQTT-enabled devices such as lamps, relays etc.
A MQTT-broker gets all the messages and dispatches them to subscribing devices.

More on the MQTT-protocol can be found here https://mosquitto.org/man/mqtt-7.html    
MQTT quality of service https://dzone.com/articles/internet-things-mqtt-quality

#### Device types
The devices in the IoT network can be one of these types:
* _Controller_ - A controller like Home Assistant or node-red.
* _Input device_ - A switch or other device controlled by humans that sends a message when operated.
* _Output device_ - A relay, lamp, fan or other device that reacts to a message and executes some physical change.
* _Sensor_ - A temperature, humidity or other sensor detecting physical values. The sensor value rather then the event of the message is of interest.

A device can also combine two or more devices types, for axample a wall switch with an integrated relay acts as an _Input device_ and an _Output device_.

#### Message types
Every MQTT-message is published on a topic. A topic is much like a file path and the first path-element represents the message type. 

    <message type> / <unit or group id> / <entity>

The message types and their quality of service are: 
* _event_ - An event has occured, like an _input device_ has been operated by a human. QoS = 2.
* _sensor_ - A sensor reading from a _sensor device_, message is sent at time intervals or when the value has changed. QoS = 0.
* _action_ - A message from a _controller_ to an _output device_ to take action, eg flip a relay or switch a lamp. QoS = 2.
* _status_ - A status change on an _output device_ that has executed some action. QoS = 0.
* _ping_ - A request to all subscribing devices to reports its meta data. QoS = 0.
* _pong_ - Sent as a response to a ping or as a result of power on of a device, "connect". LWT is "disconnect". QoS = 0.
* _hkset_ - HomeKit action message sent from the HomeKit app to change the state of an accessory.
* _hkstatus_ - HomeKit status message sent to update the indicated state of an accessory in the HomeKit app.

The differentiation between a _sensor_ and an _event_ can be difficult to make. Try to think of it as a _sensor_ message contains an environmental value such as a temperature, a door status being changed is an _event_ and not a sensor value.

#### Unit id
Each device except the controller must have an unique identifier. The naming convention is to include some type of hint as to what device it is and append a number or string. Example on unit ids:

* wasw9 - A wall switch device with number 9 added
* tehu12 - A temp/humidity/rely device with number 12 added

#### Group id
The group identifier enables for the controller to perform the same action on a number of devices at the same time.
Since each application of devices has it's unique requirements there is no naming convention.
It is important to note that all devices grouped together with the same group id are expected to be able to respond to the messages published to the group.

#### Entities
A MQTT-message is targeted to a device or group of devices by the topic. The last path element of the topic is the entity and specifies the entity of the device. A device can have one or more entities, for example:

- Actuators can have
  - relay
  - light
- Input devices can have
  - switch
- Sensors can have
  - temp
  - humid
  - light
  - pressure
  - value
  - electricity/power
  - electricity/energy

## Topic structure
Before we dive into scenarios, this is the structure of a MQTT-topic:

    <message type> / <unit- or group-identifier> / <entity>

Subscribers can then subscribe to topics like:

* sensor/# - get all sensor values from all _sensor devices_
* sensor/+/temp - get all temperature sensor values from all _sensor devices_
* sensor/tehu10/temp - get all temperature sensor values from _sensor device_ with uit id "tehu10"
* pong/+/status - get all connect/disconnect messages
* status/+/relay - get all status changes from all relays

## Payloads

Payloads with more than one value or property should be represented as JSON, simple values can be represented just with the value.

* { "temp": 12.2, "humid": 44 }
* "off"
* "on"
* 1

## Scenarios
Here we describe the most common scenarios of messaging between devices.

#### Controller initiated
- _Controller_ sends _action_ -> _Output device_, results in
  - _Output device_ sends _status_ -> _Controller_
- _Controller_ sends _action_ -> Group of _Output devices_
  - _Output devices_ sends _status_ -> _Controller_

#### Device initiated
- _Sensor device_ sends _sensor_ -> _Controller_ 
- _Input device_ sends _event_ -> _Controller_ 

A device can also act as an Input device and Output device in the same unit, for example a wall switch with integrated relay. When a human switches the wall switch:

- _Input device_ sends _event_ -> _Controller_, and then
  - _Output device_ sends _status_ -> _Controller_ 

#### Status scenarios
- _Controller_ sends _ping_ -> Every _Input/Output/Sensor device_, results in
  - _Input/Output/Sensor device_ sends _pong_ -> _Controller_ 
- _Input/Output/Sensor device_ powers up and sends _pong_(connect) -> _Controller_ 
- _Input/Output/Sensor device_ powers down and sends _pong_(disconnect) -> _Controller_ 




