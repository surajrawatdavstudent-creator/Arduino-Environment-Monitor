# Arduino Uno pinout

Use the labels printed on each module to identify its pins. The LCD is a parallel 16×2 display.

| Component | Pin or signal | Connection |
| --- | --- | --- |
| DHT11 module | VCC, DATA, GND | 5V, D7, GND |
| HC-SR04 | VCC, TRIG, ECHO, GND | 5V, D8, D9, GND |
| LCD | VSS, R/W | GND |
| LCD | VDD | 5V |
| LCD | VO | Contrast potentiometer wiper |
| LCD | RS, E | D12, D11 |
| LCD | D4, D5, D6, D7 | D5, D4, D3, D2 on the Uno |
| LCD | D0–D3 | Unused |

Connect the contrast potentiometer’s outer terminals to 5V and GND. For the LCD backlight, follow the module’s resistor and supply requirements.
