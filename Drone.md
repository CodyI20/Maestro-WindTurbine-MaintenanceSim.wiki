# Prototypes

https://github.com/user-attachments/assets/31a282db-145f-41f0-bff5-77acad18389d

This is the first prototype of the drone movement and camera feed display inside Unreal Engine.


https://github.com/user-attachments/assets/a860b61d-bcb7-4a45-b2c9-9bd6f20987c4

This is the polished prototype which includes full and smooth movement options, including gamepad support and the first person template.


https://github.com/user-attachments/assets/49ecb2b9-56f7-482c-81c7-1dd17fdf1eb3

This is the pre-alpha VR gameplay footage of the drone with all the interactions present in the version.


https://github.com/user-attachments/assets/f90c4f99-7f87-4e6d-9dc0-dcb2868f0cfa

This is the alpha VR gameplay footage of the drone. To control the drone, the player needs to enter an area, currently marked on the ground with a white plane, and press the drone interaction button. It also includes the textured drone created by our artist Jassim Johnson.





# Process
The drone is a pawn which gets possessed by the player using a special key, dictated by the IA_Toggle input action (one important aspect to note is that the IA_Toggle needs to have a "Pressed" trigger added, to prevent the action from being activated constantly while the toggle button is being held down). It uses Unreal Engine flight controls, via the "FloatingPawnMovement" component. The possession, movement and camera logic is currently done using blueprints. 

Unreal Engine uses a smart system for the input commands, which allows for easy scalability and reacts extremely well to change. It is done via the **Input Mapping Context**. In Epic developers' words:

<<The basic structure of an Input Mapping Context is a hierarchy with a list of Input Actions at the top level. Under the Input Action level is a list of user inputs that can trigger each Input Action, such as keys, buttons, and movement axes.

The bottom level contains a list of Input Triggers and Input Modifiers for each user input, which you can use to determine how an input's raw value is filtered or processed, and what restrictions it must meet in order to drive the Input Action at the top of its hierarchy.>>[Unreal Engine Documentation  - Enhanced Input](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine#:~:text=The%20basic%20structure,of%20its%20hierarchy.)

Currently, the project uses the default Input Mapping Context (IMC for short), namely the "IMC_Default_Main". It is, however, adapted to the needs of the application, with new actions ("IA_Toggle", "IA_UpDown") and updated previously existing ones.

# Controls

As previously mentioned, the controls are highly and easily customizable, however, the current layout is as follows:

### Keyboard & Mouse:

'W','A','S','D':  **Movement on the XY plane ('W'/'S' - Forward/Backward; 'A'/'D' - Strafe left/right)**

'Q', 'E':  **Movement on the Z-axis ('Q'/'E' - Downwards/Upwards)**

Mouse X movement: **Turn around**

Mouse Y movement: **Camera pitch**

'F': **Toggle drone**

### Gamepad (Xbox for reference):

Left joystick:  **Movement on the XY plane**

LT/RT: **Movement on the Z-axis (LT - Downwards; RT - Upwards)**

Right joystick X-axis (aka left-right): **Turn around**

Right joystick Y-axis (aka up-down): **Camera pitch**

Top face button ('Y'): **Toggle drone**

### VR controllers (Meta Quest 3 for reference):

Left controller joystick: **Movement on the XY plane**

Left controller Trigger/Right controller Trigger: **Movement on the Z-axis (LT - Downwards; RT - Upwards)**

Right controller joystick X-axis (aka left-right ): **Look around**

Right controller joystick Y-axis (aka up-down): **Camera pitch**

Right controller top face button ('B'): **Toggle drone**

<img width="1024" height="450" alt="image" src="https://github.com/user-attachments/assets/7807e388-976e-485b-bb30-13d823a88822" />


-----------------------------------------------------------------------------------


_**NOTE 1: The Up/Down camera look movement is clamped to avoid unnatural behavior.**_

_**NOTE 2: These keybinds represent the default layout. The application will have a settings menu which will allow users to change the input mappings**_


## TV

The TV is comprised of a screen, whose material takes in a render target texture. The render target's content is dictated by the SceneCaptureComponent2D found on the drone, conveniently named "DroneCamera".

Its inner workings are quite straightforward, since the Unreal Engine components take care of everything related to displaying the camera feed. [Unreal Engine Documentation - Screen Capture 2D](https://dev.epicgames.com/documentation/en-us/unreal-engine/1.7---scene-capture-2d?application_version=4.27)

The connection between the Render Target and the SceneCaptureComponent2D is done via a blueprint located on the TV actor, which searches for the DroneCamera(SceneCaptureComponent2D Object Reference) and assigns its contents to the Render Target, which is then used set onto the material.

<img width="1500" height="450" alt="image" src="https://github.com/user-attachments/assets/2339e9e7-3ef2-4ac0-98c5-113b025f7efd" />


<img width="1200" height="550" alt="image" src="https://github.com/user-attachments/assets/98a22773-ae82-4910-bb00-734d83b4ef9e" />



# Sources
I would like to express my gratitude towards these two tutorials that made the result possible:

[Render camera to texture](https://www.youtube.com/watch?v=qMJRqwgEyqo&list=PLGHeZfzv8qXfopKVaAoja1MCfnhYyWg_k&ab_channel=TheGameDevCave)

[Unreal Engine drone tutorial](https://www.youtube.com/watch?v=-Ck8Jteqq-E&list=PLGHeZfzv8qXfopKVaAoja1MCfnhYyWg_k&index=3&ab_channel=ReidsChannel)

[Unreal Engine Documentation - Enhanced Input](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine#:~:text=The%20basic%20structure,of%20its%20hierarchy.)

[Unreal Engine Documentation - Screen Capture 2D](https://dev.epicgames.com/documentation/en-us/unreal-engine/1.7---scene-capture-2d?application_version=4.27)
