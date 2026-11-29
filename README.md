# Arduino Environment Monitor

An Arduino Uno combines temperature, relative humidity and distance sensing on one 16×2 LCD. The display alternates between the DHT11 readings and HC-SR04 distance about every two seconds.

![Built Arduino monitor with LCD and sensors](media/prototype-01.jpeg)

[Sensor-side view](media/prototype-03.jpeg) · [Overhead wiring photo](media/prototype-04.jpeg)

## How it works

![DHT11 and HC-SR04 readings alternate on a single LCD](docs/project-flow.svg)

## Hardware

| Component | Signal connections on the Uno |
| --- | --- |
| DHT11 | DATA → D7 |
| HC-SR04 | TRIG → D8, ECHO → D9 |
| 16×2 parallel LCD | RS → D12, E → D11, D4–D7 → D5, D4, D3, D2 |

[Full pin-by-pin wiring guide](hardware/pinout.md)

## Run the sketch

1. Install **DHT sensor library by Adafruit** and its dependencies, plus **LiquidCrystal**.
2. Open the [Arduino sketch](firmware/Ultrasonic_Distance_dh11_lcd/Ultrasonic_Distance_dh11_lcd.ino). In Arduino IDE, select **Arduino Uno** and its USB port, then upload the sketch.
3. Check that the LCD alternates between the two screens. Move a flat target in front of the ultrasonic sensor to check the distance display.

The distance screen shows `No Echo` when the sensor times out. A failed DHT11 read can appear as `nan` on the LCD.

## Related builds

[DHT11 Monitor](https://github.com/surajrawatdavstudent-creator/Arduino-DHT11-Temperature-Humidity-Monitor) and [Ultrasonic Distance Measurement](https://github.com/surajrawatdavstudent-creator/arduino-ultrasonic-distance-measurement) show the individual sensor experiments. The [Smart Security Monitor](https://github.com/surajrawatdavstudent-creator/Arduino-Smart-Security-Monitoring-System) adds a keypad and access feedback.

## License

[MIT](LICENSE)
