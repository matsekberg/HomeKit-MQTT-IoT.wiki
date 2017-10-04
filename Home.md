## General

MQTT-messages are interchanged on MQTT-topics between multiple devices, one of the devices is usually a controller and the other being one of the other device types.
A MQTT-broker gets all the messages and dispatches them to subscribing devices.

#### Device types
The devices in the IoT network can be one of these types:
* _Controller_ - A controller like Home Assistant or node-red.
* _Input device_ - A switch or other device controlled by humans that sends a message when operated.
* _Output device_ - A relay, lamp, fan or other device that reacts to a message and executes some physical change.
* _Sensor_ - A temperature, humidity or other sensor detecting physical values. The sensor value rather then the event of the message is of interest.

A device can also combine two or more devices types, for axample a wall switch with an integrated relay acts as an _Input device_ and an _Output device_.

#### Message types
Every MQTT-message is published on a topic. A topic is much like a file path and the first path-element represents the message type. The message types are: 
* _event_ - An event has occured, like an _input device_ has been operated by a human.
* _sensor_ - A sensor reading from a _sensor device_, message is sent at time intervals or when the value has changed.
* _action_ - A message from a _controller_ to an _output device_ to take action, eg flip a relay or switch a lamp.
* _status_ - A status change on an _output device_ that has executed some action.
* _ping_ - A request to all subscribing devices to reports its meta data.
* _pong_ - Sent as a response to a ping or as a result of power on of a device, "connect". LWT is "disconnect"

The differentiation between a _sensor_ and an _event_ can be difficult to make. Try to think of it as a _sensor_ message contains an environmental value such as a temperature, a door status being changed is an _event_ and not a sensor value.

## Scenarios

#### Controller initiated
- _Controller_ sends _action_ -> A _Output device_, results in
  - _Output device_ sends _status_ -> _Controller_
- _Controller_ sends _action_ -> A group of _Output devices_
  - _Output devices_ sends _status_ -> _Controller_

#### Device initiated
- _Sensor device_ sends _sensor_ -> _Controller_ 
- _Input device_ sends _event_ -> _Controller_ 

A device can also act as an Input device and Output device in the same unit, for example a wall switch with integrated relay. When a human switches the wall switch:

- _Input device_ sends `event` -> _Controller_, and then
  - _Output device_ sends _status_ -> _Controller_ 

#### Status scenarios
- _Controller_ sends _ping_ -> Every _Input/Output/Sensor device_ results in
  - _Input/Output/Sensor device_ sends _pong_ -> _Controller_ 
- _Input/Output/Sensor device_ powers up and sends _pong_(connect) with LWT (disconnect) -> _Controller_ 


### Topic structure

<type of topic> / <unit/group identifier> / <entity>

Type of topic:
* event
* sensor
* action
* status
* ping
* pong

Unit identifier

Entity:
- Actuators like
  - relay
  - matrix
- Input devices like
  - switch
- Sensors like
  - temp
  - humid
