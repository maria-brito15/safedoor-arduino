# SafeDoor

[Português](README.md) · **English**

An Arduino door controller that opens and closes according to the light level, announces visitors and can be controlled from an app built with MIT App Inventor, over Bluetooth. The app is in Portuguese.

![Arduino UNO](https://img.shields.io/badge/Arduino-UNO-00878F?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)

> **Status:** the voice commands send `PF`, `PA` and `VL`, but the Arduino code only recognizes commands `A` to `G`. As a result, locking, unlocking and turning on visitor mode by voice do not work on the board yet.

## Features

- Opens and closes automatically using the light sensor (LDR)
- Manual door control from the app
- Doorbell that announces "visitor detected" on the phone
- 10-second visitor mode, which then restores the alarm state
- Alarm toggled by shaking the phone
- LEDs showing the door and alarm state

## Tech stack

| Layer | Choice |
|---|---|
| Board | Arduino UNO, programmed in C++ with the `Servo` library |
| App | MIT App Inventor, with speech recognition and synthesis |
| Communication | Bluetooth, over serial at 9600 baud |

## Wiring

| Component | Pin |
|---|---|
| Doorbell button | 2 |
| Buzzer | 8 |
| Servo motor | 9 |
| Red alarm LED | 10 |
| Green alarm LED | 11 |
| Red door LED | 12 |
| Green door LED | 13 |
| LDR sensor | A2 |

- [Tinkercad wiring image](https://ibb.co/sJ1s44V4)
- [App Inventor blocks](https://ibb.co/G4RyhND1)

## Getting started

1. Build the circuit following the table above.
2. Open `safeDoor.cpp` in the Arduino IDE and upload it to the board.
3. Import `SafeDoor.aia` into [MIT App Inventor](https://appinventor.mit.edu/) and install the app on your phone.
4. Pair the phone with the Bluetooth module and connect from the app.

## Commands

The board takes commands over serial or Bluetooth:

| Command | Action |
|---|---|
| `A` | Closes the door |
| `B` | Opens the door |
| `C` | Turns the alarm on |
| `D` | Turns the alarm off |
| `E` | Turns on visitor mode |
| `F <value>` | Adjusts the buzzer |
| `G 0` or `G 1` | Turns automatic control off or on |

When the doorbell rings, the board sends `VD` to the app. In automatic mode, the door reacts to a light sensor threshold of 500.

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
