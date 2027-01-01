# AquaStrike

AquaStrike is a small fire response prototype for Arduino. When the flame sensor sees a fire, it sounds a buzzer and turns on a water pump. Both stop when the flame is gone.

## How it works

The sensor is read about every 150 ms. The pump starts only after four readings in a row show a flame, and stops only after four in a row show none. This keeps one false reading from switching the pump.

## Wiring

| Part | Arduino pin |
|---|---|
| Flame sensor (digital output, LOW means flame) | 2 |
| Relay for the pump | 7 |
| Buzzer | 8 |

Power the pump from its own supply through the relay, and keep the electronics away from the water.

## Run it

Open `FIREPUMP_WORKING.ino` in the Arduino IDE, choose your board and port, and upload.

This is a school prototype. It is not a replacement for a real fire alarm or extinguisher.
