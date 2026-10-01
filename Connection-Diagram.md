```mermaid
stateDiagram-v2
    [*] --> Controller

    Controller --> wifi

    wifi --> pi4B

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

    Eval_Guess --> End_Game : Matching_Input
    End_Game --> CLEANUP : client disconnect
    CLEANUP --> Wait_For_Conn
```