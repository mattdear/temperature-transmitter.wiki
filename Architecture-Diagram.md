This diagram shows an overview of the proposed system.

![Architecture Diagram](https://github.com/mattdear/temperature_transmitter/blob/docs/Architecture%20Diagram/architecture_diagram.png)

The on-site hardware includes Raspberry Pis that periodically transmit sensor readings from the attached thermistors and flow sensors to a shared message broker.

Each message contains:
- The region/site/transmitter path that the readings come from 
- The time that the readings were taken
- The flow rate during the readings
- Calibration coefficients for each thermistor
- The temperature before and after the test load
- The calculated power

These messages are automatically saved from the broker into storage, where they are later loaded into a visualisation suite for display to a user. The visualisation component also handles monitoring values and alerts.