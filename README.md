# AquaStrike

## About

AquaStrike is a small fire response prototype for Arduino. When the flame sensor sees a fire, it sounds a buzzer and turns on a water pump. Both stop when the flame is gone.

It is a school prototype and does not replace a real fire alarm or extinguisher.

## How it works

```mermaid
flowchart TD
    A[Read the<br/>flame sensor] --> B{Flame in 4<br/>readings in a row?}
    B -- Yes --> C[Buzzer and<br/>pump ON]
    B -- No --> D{No flame in 4<br/>readings in a row?}
    D -- Yes --> E[Buzzer and<br/>pump OFF]
    D -- No --> F[Keep the<br/>current state]
    C --> A
    E --> A
    F --> A
```

The sensor is read about every 150 ms. Waiting for four readings in a row takes about half a second. This keeps one false reading, such as a reflection, from switching the pump on and off.

## Parts

- Arduino board
- Flame sensor with a digital output
- Relay module
- Small water pump with its own power supply
- Buzzer
- Water container, tube and jumper wires

## Wiring

| Part | Arduino pin | Signal |
|---|---|---|
| Flame sensor | 2 | LOW means flame |
| Relay for the pump | 7 | HIGH turns the pump on |
| Buzzer | 8 | HIGH turns the sound on |

If your relay module switches on with LOW, reverse the two relay values in the sketch.

## Run it

1. Download `FIREPUMP_WORKING.ino` and open it in the Arduino IDE.
2. Connect the parts as shown in the table.
3. Choose your board and port, then upload.
4. Check first without water that the buzzer and relay respond to the sensor.

## Settings you can change

| In the code | Now | Effect |
|---|---|---|
| `delay(150)` | 150 ms | Time between readings |
| `fireCount > 3` | 4 readings | How sure it must be before starting the pump |
| `noFireCount > 3` | 4 readings | How sure it must be before stopping the pump |

## Safety

- Power the pump from its own supply through the relay, not from an Arduino pin.
- Keep the electronics away from the water.
- Test only with a very small flame, with an adult and a real extinguisher nearby.
- Never use water on an electrical or oil fire.

## Current limits

- One sensor covers only the direction it points to.
- Strong sunlight can look like a flame to this kind of sensor.
- It does not send alerts or check the water level.

## Author

[Carl Justin Lumanglas](https://github.com/cjustindevs)
