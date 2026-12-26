# Remote-Controlled Robo Race Car

A four-wheel, four-motor remote-controlled car designed and built for a robo race competition. It is driven by hand with a FlySky FS-i6 radio transmitter.

![Robo race car seen from above, with motor driver, wiring and receiver](images/robo-race-car-top.jpg)

## Videos

- [Motor and wheel test](motor-test.mp4): all four motors spinning before being fitted to the chassis
- [Chassis assembly](assembly.mp4): fixing the motors and electronics in place
- [Full build video on LinkedIn](https://www.linkedin.com/posts/hithesh-s-b16795414_roborace-robotics-roboticsengineering-ugcPost-7536466229352529921-rBrs/)

## Design

- **Four geared DC motors**, one for each wheel
- **Large off-road tyres** for grip
- **Flat plate chassis** with the motors underneath and the electronics on top
- **Radio control** through a FlySky FS-i6 transmitter and an on-board receiver

![Underside of the car, showing the four motors](images/robo-race-car-motors.jpg)

## Hardware

![Parts before assembly](images/parts.jpg)

| Part | Purpose |
|---|---|
| FlySky FS-i6 transmitter (2.4 GHz, AFHDS 2A) and receiver | Remote control |
| 4 geared DC motors | Drive |
| 4 off-road wheels with brass hex couplings | Grip and motor connection |
| Motor driver with heatsink | Powers the motors |
| 5200 mAh battery | Power |
| iMAX B6AC 80 W balance charger | Battery charging |

## How it works

```mermaid
flowchart LR
    A[FlySky FS-i6 transmitter] -->|2.4 GHz radio| B[Receiver on car]
    B --> C[Motor driver]
    D[Battery] --> C
    C --> E[Left and right motors]
    E --> F[Four wheels]
```

## Build steps

1. Selected the motors, wheels, radio and battery
2. Joined the wheels to the motor shafts with couplings
3. Tested all four motors together

![Testing all four motors with their wheels](images/drivetrain-motor-test.jpg)

4. Fixed the motors to the chassis
5. Mounted and wired the motor driver and receiver

## Skills used

Mechanical assembly, DC motor interfacing, radio control, power wiring, testing and troubleshooting.

## Author

Hithesh S Gowda, Electrical and Electronics Engineering, RRCE Bengaluru
