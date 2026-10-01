```mermaid
stateDiagram-v2
    [*] --> Controller

    Controller --> pi_network_(wifi)

    pi_network_(wifi) --> pi4B

    pi4B --> Teensy
    pi4B --> Giga
    pi4B --> 5v

    5v --> Giga
    5v --> Teensy

    Giga --> Motor_controller1
    Giga --> Motor_controller2
    Giga --> LimitSwitch1
    Giga --> LimitSwitch2

    Motor_controller1 --> Drive
    Motor_controller2 --> Excavation

    
    Teensy --> Lidar

```