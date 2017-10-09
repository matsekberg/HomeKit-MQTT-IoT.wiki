## Architecture

The components I use in my home automation setup includes:

* HomeKit from Apple
* Mosquitto MQTT broker
* homekit2mqtt to create accessories in homekit

HomeKit enables control of all devices using HomeKit compatible apps on AppleTV, iPhone and iPads.

The configuration of homekit2mqtt generates accessories in HomeKit that communicates with the hardware using MQTT.

Mosquitto has several tasks:

* Map physical device topics to logical topics
* Implements automations
* Logs sensor data to InfluxDB


Look to the right for content pages --->
