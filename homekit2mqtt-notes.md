I use the package [homekit2mqtt](https://github.com/hobbyquaker/homekit2mqtt) which is built on [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS/) to interconnect my sensors and actuators with HomeKit.
Here you can find configuration notes for the accessory types I use.

[Accessories supported by homekit2mqtt](https://github.com/hobbyquaker/homekit2mqtt/tree/master/accessories)

[HomeKit documentation](https://developer.apple.com/documentation/homekit)

## Temperature sensor

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypetemperaturesensor)

#### homekit2mqtt config

    "LabbTemp": {
      "id": "TempLabb",
      "name": "Temp i Labb",
      "service": "TemperatureSensor",
      "manufacturer": "Mats Ekberg",
      "model": "TEHU",
      "topic": {
        "statusTemperature": "pv7/labb/temp"
      },
      "payload": {
        "fahrenheit": false
      },
      "config": {}
    }

#### Topics

statusTemperature: pv7/labb/temp - temperature from the sensor is published on this topic at regular intervals.

## Humidity sensor

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypehumiditysensor)

#### homekit2mqtt config

    "LabbFukt": {
      "id": "FuktLabb",
      "name": "Fukt i Labb",
      "service": "HumiditySensor",
      "manufacturer": "Mats Ekberg",
      "model": "TEHU",
      "topic": {
        "statusHumidity": "pv7/labb/humid"
      },
      "payload": {
        "fahrenheit": false
      }
    }
}

#### Topics

statusHumidity: pv7/labb/humid- humidity from the sensor is published on this topic at regular intervals.

## Light

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypelightbulb)

#### homekit2mqtt config

    "DuschLampa": {
      "id": "DuschLampa",
      "name": "Lampa i dusch",
      "service": "Lightbulb",
      "manufacturer": "Mats Ekberg",
      "model": "THSW",
      "topic": {
        "setOn": "pv7/dusch/light/set",
        "statusOn": "pv7/dusch/light/status"
      },
      "payload": {
        "onFalse": "off",
        "onTrue": "on"
      }
    }

#### Topics

setOn: pv7/dusch/light/set - a status message is sent on this topic when the user clicks the light button in the  Home app

statusOn: pv7/dusch/light/status - ???

## Fan

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypefan)

#### homekit2mqtt config

    "LabbFläkt": {
      "id": "LabbFläkt",
      "name": "Fläkt i Labb",
      "service": "Fan",
      "manufacturer": "Mats Ekberg",
      "model": "THSW",
      "topic": {
        "setOn": "pv7/labb/fan/set",
        "statusOn": "pv7/labb/fan/status"
      },
      "payload": {
        "onFalse": "off",
        "onTrue": "on"
      }
    }

#### Topics

setOn: pv7/labb/fan/set - 

statusOn: pv7/labb/fan/status - 

## Outlet

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypeoutlet)

#### homekit2mqtt config

    "LabbOutlet": {
      "id": "LabbOutlet",
      "name": "Outlet i Labb",
      "service": "Outlet",
      "manufacturer": "Mats Ekberg",
      "model": "THSW",
      "topic": {
        "setOn": "pv7/labb/outlet/set",
        "statusOn": "pv7/labb/outlet/status",
        "statusOutletInUse": "pv7/labb/outlet/inuse"
      },
      "payload": {
        "onFalse": "off",
        "onTrue": "on",
        "onOutletInUse": "inuse"
      }
    }

#### Topics

setOn: pv7/labb/outlet/set - 
statusOn: pv7/labb/outlet/status - 
statusOutletInUse: pv7/labb/outlet/inuse - 


## Switch

[HomeKit](https://developer.apple.com/documentation/homekit/hmservicetypeswitch)

#### homekit2mqtt config

    "TouchSwitch": {
      "id": "TouchSwitch",
      "name": "Touchswitch",
      "service": "Switch",
      "manufacturer": "Mats Ekberg",
      "model": "THSW",
      "topic": {
        "setOn": "pv7/labb/touch/set",
        "statusOn": "pv7/labb/touch/status"
      },
      "payload": {
        "onFalse": "off",
        "onTrue": "on"
      }
    }

#### Topics

setOn: pv7/labb/touch/set - 
statusOn: pv7/labb/touch/status - 

