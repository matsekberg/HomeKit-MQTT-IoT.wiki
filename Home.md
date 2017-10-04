## General

Devices:
* Controller - A MQTT-broker or other controller like Home Assistant.
* Input device - A switch or other device controlled by humans that sends a message when operated.
* Output device - A relay, lamp, fan or other device that reacts to a message and executes some physical change.
* Sensor - A temperature, humidity or other sensor detecting physical values. The sensor value rather then the event of the message is of interest.

Message types:
* event - An event has occured, like a input device has been operated.
* sensor - A sensor reading from a sensor device, message is sent in cycles or when the value has changed.
* action - A message from a controller to an output device to take action, eg flip a relay or switch a lamp.
* status - A status change on an output device that has executed some action.
* ping - A request to all subscribed devices to reports its meta data.
* pong - Sent as a response to a ping or as a result of power on of a device, "connect". LWT is "disconnect"

Scenarios:

- _Controller_ sends _action_ -> A _Output device_, results in
  - _Output device_ sends _status_ -> _Controller_
- _Controller_ sends _action_ -> A group of _Output devices_
  - _Output devices_ sends _status_ -> _Controller_
- _Sensor device_ sends _sensor_ -> _Controller_ 
- _Input device_ sends `event` -> _Controller_ 
- _Controller_ sends _ping_ -> Every _Input/Output/Sensor device_ results in
  - _Input/Output/Sensor device_ sends _pong_ -> _Controller_ 
- _Input/Output/Sensor device_ powers up and sends _pong_(connect) with LWT (disconnect) -> _Controller_ 

A device can also act as an Input device and Output device in the same unit, for example a wall switch with integrated relay. When the user switches thw wall switch:

- _Input device_ sends `event` -> _Controller_, and then
  - _Output device_ sends _status_ -> _Controller_ 
## Topic structure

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
