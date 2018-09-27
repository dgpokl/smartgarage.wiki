
If you do decide to try adding a second opener, keep in mind:
- My installation script does not require a camera. There is an option for configuring just the Pi.
- You would need at least a second magnetic switch for the second door.
- The garage door opener plugin I am using is built to handle 2 openers. It is set up to use GPIO pins 5 and 20 for the first door (the same ones I show in the video), and GPIO pins 6 and 21 for the second door. You would basically repeat the same wiring steps, but use the other pins and the 2nd channel on the relay.
- The plugin has a sample config.json for using 2 doors here (source https://github.com/benlamonica/homebridge-rasppi-gpio-garagedoor/blob/master/scripts/var/lib/homebridge/config-sample-two-doors.json )

```
{
    "bridge": {
        "name": "Garage",
        "username": "01:23:45:67:89:AB",
        "port": 51826,
        "pin": "123-45-678"
    },

    "description": "Garage Door HomeBridge Config, please file bugs at https://github.com/benlamonica/homebridge-rasppi-gpio-garagedoor/issues/new",

    "note":"The below accessories show how you can configure 2 garage doors at once. If you only have 1 garage door, remove one of the below blocks. The below config is the bare minimum configuration needed. You can configure other options (see the README.md for more detail)",

    "accessories": [{
        "accessory": "RaspPiGPIOGarageDoor",
        "name": "Large Garage Door",
        "doorSwitchPin": 5,
        "doorSwitchPressTimeInMs": 1500,
        "doorSwitchValue": 1,
        "closedDoorSensorPin": 20,
        "closedDoorSensorValue": 1,
        "doorPollInMs": 4000,
        "doorOpensInSeconds": 14
    }, {
        "accessory": "RaspPiGPIOGarageDoor",
        "name": "Small Garage Door",
        "doorSwitchPin": 6,
        "doorSwitchPressTimeInMs": 1500,
        "doorSwitchValue": 1,
        "closedDoorSensorPin": 21,
        "closedDoorSensorValue": 1,
        "doorPollInMs": 4000,
        "doorOpensInSeconds": 14
    }],

    "platforms": []
}
```