
https://github.com/user-attachments/assets/48e89d41-9ec7-4eca-b9b6-32855bdae13b


# Introduction
Some instruments need haptic feedback implementation, which results in vibration feedback in the VR Controllers.<br>
One of those instruments is the bristle blaster, a tool used to scrape off protective coatings.<br>
To achieve a realistic feeling when using this instrument in the VR simulation, this haptic feedback was extended to be adaptive,<br>
changing it's intensity based on how much it's pressed against a surface.

# Setup
A placeholder blueprint was first created, to be able to setup the functionality, without having to wait for the full model.<br>
The blue cylinder would be the handle to grab and hold onto, and the black and white parts above would be used to determine the pressure applied.<br>
While the outer black layer would only check for overlaps, letting objects pass through, the white part would be responsible to actual block collision.<br>
This way it would be possible to differentiate between the teeth of the instrument, and the edge or body.<br>
As such, inside setup, the radius between the end of the black part, and the end of the white were calculated for later use.

<img width="188" height="360" alt="bristle blaster" src="https://github.com/user-attachments/assets/fb249736-ccae-4ad0-a922-8faa3f49f78f" />

To be able to play the desired haptic feedback in the first place, a Haptic Feedback Effect Curve asset was created,<br>
that simply plays a short buzz by default.
<img width="1130" height="320" alt="image" src="https://github.com/user-attachments/assets/dbb1d73a-dee3-4d08-b046-752c578d8d4f" />


# Calculating Haptic Feedback Scale
The scale with which the haptic feedback was to be applied, needed to be calculated based on the collision depth.<br>
To simplify the process, without having to refactor base code, raycasts were used in a for loop,<br> 
rotating their direction around the pitch axis, checking for collision with any object.<br>
Using the priorly calculated radius, the distance value of the raycast is then mapped from 0 to 1,<br> 
to be used for the scaling purpose.

<img width="1234" height="219" alt="image" src="https://github.com/user-attachments/assets/23e07ed1-51ba-4344-857c-596293795805" />
<img width="1227" height="529" alt="image" src="https://github.com/user-attachments/assets/4ac2cb5b-1dfb-4472-a536-76e7ed2e1805" />

Additionally, since the instrument would be able to be held on different spots with varying distance from the top,<br>
the scale value itself was also multiplied, based on the slot taken up by the hand.<br>
<br>
The same scale was also to be used, for dynamic mask painting, changing the opacity of the applied texture.

# Applying Haptic Feedback
To keep the code decoupled from responsibilities, the actual application of haptic feedback<br> 
was done inside the VR Character blueprint.<br>
The character gets the grabbed object reference when interacted with, which it then uses to get the values needed,<br>
in this case the scale and the hand sockets in use.

<img width="1031" height="625" alt="image" src="https://github.com/user-attachments/assets/34a6610d-1322-42a9-80c9-26d28b050980" />

# Outdated
## Mesh Collision based Scale Determination
As soon as a collision is happening with a valid object, a function allows to get a scale, which can be used<br> 
to apply adaptive haptic feedback with.<br>
First, the closest point on the surface of the collided object is determined. Using the radius of the instrument,<br> 
the collision depth can be determined, which in return can be mapped to a value from 0 to 1, acting as the new scale.

<img width="1116" height="405" alt="image" src="https://github.com/user-attachments/assets/ef4204b5-3834-47e5-a907-ec5a9a4a10b7" />
<img width="1259" height="307" alt="image" src="https://github.com/user-attachments/assets/22c81d1f-a42b-4e26-8c23-0a2c14b6104a" />