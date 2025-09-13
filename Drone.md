https://github.com/user-attachments/assets/a12bba2e-1006-46a4-8eab-6107f512a0a4

This is the first prototype of the drone movement and camera feed display inside Unreal Engine.

# Process
The drone is a pawn which gets possessed by the player using a special key ('F' at this stage of the prototype). It then uses Unreal Engine flight controls alongside blueprint code which allows for smooth, somewhat realistic, movement. This is currently done via the IMC_Default input mapping context, meaning ('W','A','S','D') for movement along the XY plane and a custom ('Q', 'E') for movement on the Z axis.

The TV is comprised of a screen, which has a material with a render target texture. The render target's content is dictated by the SceneCaptureComponent 2D found on the drone (aka the drone camera).




# Sources
I would like to express my gratitude towards these two tutorials that made the result possible:

[Render camera to texture](https://www.youtube.com/watch?v=qMJRqwgEyqo&list=PLGHeZfzv8qXfopKVaAoja1MCfnhYyWg_k&ab_channel=TheGameDevCave)

[Unreal Engine drone tutorial](https://www.youtube.com/watch?v=-Ck8Jteqq-E&list=PLGHeZfzv8qXfopKVaAoja1MCfnhYyWg_k&index=3&ab_channel=ReidsChannel)

