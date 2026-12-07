---
layout: project
title: "System Dissection & Exploration - The Sphero Robot"
description: Class Project, System Dynamics
technologies: [Mechanical Dissection, Motor Encoders, Block Diagrams, System Modeling, State Space Models, Transfer Functions]
image: /assets/images/Sphero_Robot.png
---

The Fast and Sphereous

Topic of Interest: Sphero Robot

Abstract:

This project focuses on the Sphero robot – a small robot inside a spherical polycarbonate shell. It is sold for children’s STEM kits to encourage exploration of programming and robotics. A Sphero robot uses a variety of sensors to track motion and orientation. Sphero robots use an IMU (Inertial Measurement Unit) that includes an accelerometer and gyroscope, as well as motor encoders. Some also use IR sensors, light sensors, magnetometers (compass) and color sensors. This portfolio entry will focus specifically on exploring the Sphero's motors and motor encoders.

Overview:

The assembly contains two motors, which each have a motor encoder consisting of a small printed circuit board (PCB) with two fixed magnetic sensors (labeled U1 and U2) and a magnet securely connected to the shaft. As the motor spins, the magnet will rotate with the shaft, and the magnetic sensors are able to detect the changing magnetic field and convert it to a digital signal that is output by the PCB (labeled OUT1 and OUT2 for each sensor) to the main circuit board. The main circuit board uses these to determine rotor position, velocity, and direction before comparing to their respective reference values. The main circuit board then outputs pulse width modulation (PWM) signals to the encoder PCB (M+ and M-), which are sent to the motor, controlling its speed and direction.

Motor Encoder Dissection:

![Labeled Image of the Motor and Encoder]({{ "/assets/images/Motor_Encoder_Sphero.png" | relative_url }})
<img src="/assets/images/Motor_Encoder_Sphero.png" width="100%" alt="Labeled Image of the Motor and Encoder">

![PCB Wiring]({{ "/assets/images/Sphero PCB Wiring.png" | relative_url }})
<img src="/assets/images/Sphero%20PCB%20Wiring.png" width="100%" alt="PCB Wiring">

Motor Encoder Analysis:

![Block Diagram]({{ "/assets/images/Sphero Block Diagram.png" | relative_url }})
<img src="/assets/images/Sphero%20Block%20Diagram.png" width="100%" alt="Block Diagram">

A user-defined reference value R(s) representing either the desired position/rotation [] or the desired velocity [ddt] of the motor is compared to the motor’s actual position or velocity, providing an error E(s) that influences the controller output U(s). In this block diagram, the controller block represents both the inner workings of the microcontroller and the motor driver, with output U(s) representing the PWM voltage signals sent to the encoder-motor system (M+ and M- on the encoder PCB). Y(s) represents the motor encoder’s outputs (OUT1 and OUT2 on the encoder PCB), which are sent back to the main circuit board, where they are converted into values representing the motor’s actual position and velocity, which are used to determine E(s).

Motor Analysis:



coming soon so stay tuned!







