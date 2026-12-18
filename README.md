# ESP32 Traffic Light Simulation

Simulates a 3-color traffic light using LEDs and ESP32.

## How it works
Cycles through Red (5s) → Yellow (2s) → Green (5s) continuously using GPIO outputs.

## Components
- ESP32 Dev Board
- Red, Yellow, Green LEDs
- 3× 220Ω resistors

## Wiring
| LED    | ESP32 Pin |
|--------|-----------|
| Red    | GPIO 2    |
| Yellow | GPIO 4    |
| Green  | GPIO 5    |

## Part of
[EC Simplified](https://www.youtube.com/@ECSimplifiedKannada) — ESP32 beginner series

