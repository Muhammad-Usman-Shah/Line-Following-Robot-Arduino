# Arduino Uno line follower

I built a two-motor robot to follow a black line on a white track. The two infrared sensors sit on either side of the line. When the line is between them, both sensors see white and the robot moves forward. When one sensor crosses the line, the robot turns towards that side.

[Arduino sketch](line_following_robot.ino) · [Circuit](circuit_diagram.jpeg) · [Test track](path_followed.jpeg) · [Report](Line_Following_Robot_Report.pdf) · [Results](Line_Following_Robot_Results.pdf)

## Check the steering

The sketch reads the right sensor on pin 11 and the left on pin 12. With this setup, white gives LOW and black gives HIGH. The motor speed setting is 180 on a scale of 0 to 255.

| Right IR Sensor | Left IR Sensor | Robot Action |
|-----------------|----------------|--------------|
| LOW | LOW | Move Forward |
| HIGH | LOW | Turn Right |
| LOW | HIGH | Turn Left |
| HIGH | HIGH | Stop |

When turning, one motor reverses while the other continues moving forward.

## Hardware Components

| Component | Project Image |
|-----------|---------------|
| Arduino Uno | [View](arduino_uno.jpeg) |
| L298N Motor Driver | [View](l298n_driver.jpeg) |
| IR Sensors | [View](ir_sensor.jpeg) |
| DC Motors | [View](dc_motor.jpeg) |
| Wheels | [View](wheels.jpeg) |
| Jumper Wires and Switch | [View](jumper_wires_and_switch.jpeg) |

**Power Supply:** 7–12 V

## Arduino Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Right IR Sensor | 11 |
| Left IR Sensor | 12 |
| Right Motor Enable (PWM) | 6 |
| Right Motor Inputs | 7, 8 |
| Left Motor Enable (PWM) | 5 |
| Left Motor Inputs | 9, 10 |

![Connections between the Uno, sensors and motor driver](circuit_diagram.jpeg)

## Run a first test

1. Open `line_following_robot.ino` in the Arduino IDE. If the IDE offers to create a matching sketch folder, accept it.
2. Check the connections against the diagram. Select **Arduino Uno** and the board’s port, then upload the sketch.
3. With the wheels raised, move a strip of black paper under each sensor in turn. Compare the wheel movement with the table before trying the track.
4. On the track, check straight sections and turns separately. If the readings change with room lighting, adjust the sensor thresholds.

## Proteus simulation

The circuit was designed and simulated using Proteus to examine the connections and motor-control operation.

![Proteus Simulation](proteus_circuit.jpeg)

[View Proteus Circuit](proteus_circuit.jpeg)

## Test track

The robot was tested on a track containing straight sections and turns.

![Robot Test Path](path_followed.jpeg)

[View Testing Path](path_followed.jpeg)

## Where the robot can lose the line

Both sensors also see white if the robot leaves the track completely. The sketch gives the same forward command in both situations. A useful next test would record how often it leaves the line over repeated laps at a fixed speed.

The sketch changes the Timer 0 prescaler for PWM on pins 5 and 6. This also affects `delay()` and `millis()`, so account for that before adding a lap timer.

Muhammad Usman Shah · Introduction to Embedded Systems, EE 252L · Namal University
