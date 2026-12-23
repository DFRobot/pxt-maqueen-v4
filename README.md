# Maqueen V4

MakeCode extension for Maqueen V4: motors, servos, ultrasonic sensor, line tracking sensors and LEDs.

## Basic usage

```blocks
basic.forever(function () {
    if (maqueen.Ultrasonic() < 10) {
        maqueen.motorStop(maqueen.Motors.All)
        maqueen.writeLED(maqueen.LED.LEDLeft, maqueen.LEDswitch.turnOn)
    } else {
        maqueen.motorRun(maqueen.Motors.All, maqueen.Dir.CW, 100)
        maqueen.writeLED(maqueen.LED.LEDLeft, maqueen.LEDswitch.turnOff)
    }
})
```

## License

MIT

Copyright (c) 2018, microbit/micropython Chinese community

## Supported targets

* for PXT/microbit

```package
maqueenV4=github:DFRobot/pxt-maqueen-v4
```
