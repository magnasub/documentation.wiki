# Overview of the project

In short:

The project aims at creating an innovative open source underwater exploration vehicle with an fpv mindset.

Vehicle would be semi autonomous, being able to accomplish sole tasks using embedded logic while still being piloted by a human. 

Dimensions would be small enough to be manageable by a single person without special tooling or gear.

It would be equipped with enough batteries to run for four hours.

Piloting, camera feeds would be transported through a gigabit link over fiber. 

Cameras would be placed so that they would enable the generation of spherical view around the vehicle, in stereo.

It is equipped with grid lasers for measurement and surface scanning.

It is also equipped with dimmable lights in all directions. 

The piloting apparatus would consist of a VR headset and a transportable console. 

They would be connected to a control base, giving power to the system and managing the communication.

Vehicle should be able to maneuver on six axis in current no faster than x knots.

Its automatic operations should cover:
1. Automatic leveling
2. Automatic stay-in-place from accelerometers
3. Automatic stay in place from cameras and accelerometers
4. Automatic scan of a surface
5. Automatic move to waypoint
6. Automatic collision avoidance from camera and/or laser
7. Automatic stop on shock detection


# Vehicle architecture
```mermaid
graph TB
    Battery[Battery Module]
    Compute[Computing Module]
    Pilot[Pilot Module]
    Camera[Camera Module]
    Comm[Communication Module]
    M1[Motor 1]
    M2[Motor 2]
    M3[Motor 3]
    M4[Motor 4]
    
    Battery -->|Power| Compute
    Battery -->|Power| Camera
    Battery -->|Power| Comm
    Battery -->|Power| M1
    Battery -->|Power| M2
    Battery -->|Power| M3
    Battery -->|Power| M4
    
    Pilot -->|Commands| Compute
    Camera -->|Images| Compute
    Comm <-->|Data| Compute
    
    Compute -->|Control| M1
    Compute -->|Control| M2
    Compute -->|Control| M3
    Compute -->|Control| M4
    
    style Battery fill:#37474f,stroke:#263238,color:#fff
    style Compute fill:#455a64,stroke:#37474f,color:#fff
    style Pilot fill:#546e7a,stroke:#455a64,color:#fff
    style Camera fill:#607d8b,stroke:#546e7a,color:#fff
    style Comm fill:#78909c,stroke:#607d8b,color:#fff
    style M1 fill:#90a4ae,stroke:#78909c,color:#263238
    style M2 fill:#90a4ae,stroke:#78909c,color:#263238
    style M3 fill:#90a4ae,stroke:#78909c,color:#263238
    style M4 fill:#90a4ae,stroke:#78909c,color:#263238
```
