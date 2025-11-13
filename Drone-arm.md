# Overview

The drone arm is a huge part of the project. It allows the operator to use the maintenance tools, such as the bristle blaster and paint brush on the drone. Below you can find showcase videos of the development stages it underwent.

https://github.com/user-attachments/assets/81cf03d2-ffe5-44e7-bfca-1550356bcf44

https://github.com/user-attachments/assets/38453403-442a-4456-bc88-acc5128ef212

# How to use

While piloting the drone, move your left arm (with the left controller in hand. It behaves like a real arm, so any movement should feel smooth, natural and intuitive.

# Development Process

In order to develop this arm, the following pieces were required:

1. A skeletal limb mesh (robot arm) - Made by Jassim
2. An animation blueprint with a FABRIK node as well as a "Final Transform" variable of type Transform to go into FABRIK's effector pin
3. The blueprints for the character and drone

Once imported into the project, the skeletal limb mesh was dragged into the drone_pawn blueprint.

<img width="373" height="205" alt="image" src="https://github.com/user-attachments/assets/08d766cf-a83d-46d7-a442-ecfb092e835c" />

An animation blueprint is then assigned to the drone_pawn asset which is used to drive the procedural animation of the robot arm

<img width="635" height="144" alt="image" src="https://github.com/user-attachments/assets/3dc4cef4-5112-4b3c-b8e9-4265e0d2637e" />

Inside the EventGraph of the drone_pawn, setting up the references and intializing the robot arm, which involves setting up some variables inside the animation blueprint

<img width="1459" height="276" alt="image" src="https://github.com/user-attachments/assets/f66598cd-2520-426d-8bd7-0d9e4f540da4" />

Inside the animation BP:

<img width="1500" height="462" alt="animation_graph" src="https://github.com/user-attachments/assets/c9e1680c-7480-415f-a96a-29ccd6f7eb81" />

<img width="494" height="631" alt="FABRIK details" src="https://github.com/user-attachments/assets/d1b44f69-392f-4a60-b90f-8768bd56e12e" />

<img width="1920" height="450" alt="animation_event_graph" src="https://github.com/user-attachments/assets/613c87e0-7cdc-48ec-b886-f4b9b2a24f36" />

The EventGraph of the animation takes care of setting the effector transform pin, based on the current relative controller location as well as an offset, which is fixed for now, but will change to a custom dynamically allocated one, based on a player's height and arm length.


