https://github.com/user-attachments/assets/df16ce20-f62f-4078-acc2-d930fb4be4ce

# Research

As there were no tutorials about applying mask mapping in a VR context, base version Unreal Engine tutorials were followed instead:
<br>
https://www.youtube.com/watch?v=299LOiYvfi4
<br>
Credits to **Tech Art Aid**

# Implementation

## Setting up Render Target

For our use-case, the Render Target (RT) is used to project whatever is drawn, onto a different texture. This is done in UV-space, to have texture coordinates independent from texture size. Since we also only want to apply a single texture on top, we set the format of the RT to "RTF R8", inside the Details settings, under "Texture Render Target 2D".

## Setting up Materials
For this to work, we need two different materials. The first one will handle applying the texture onto the other texture, using the RT.
We start by applying tiling for the material, to have the texture scaled up or down. Then we lerp the different textures, based on the RT we are using. To add the RT to the material, search for the "Texture Sample" node, and set it's default texture to your previously created RT.

<img width="891" height="599" alt="image" src="https://github.com/user-attachments/assets/79094831-1f50-4d30-bbd1-aa7eddce37aa" />

After this is done, we create another material, representing the actual brush we're using to paint. A Vector3 (RGB) parameter will be used to parse the UV-coordinates (x = R, y = G), as well as whether there was a collision in the first place (bool = B). Using different translations and parameters, we then Remap those gathered UV values to shape the brush.

<img width="880" height="597" alt="image" src="https://github.com/user-attachments/assets/95361ed5-9832-48af-85e0-519d7207f79b" />

The result of this, we then use to set the opacity of the texture applied. A "TextureSampleParameter2D" is also needed, to ensure proper drawing.

<img width="683" height="781" alt="image" src="https://github.com/user-attachments/assets/e36953ab-393a-4ab4-964c-ba3e62cab62a" />

## Creating a Blueprint used as Canvas

Our goal is to first create a dynamic material instance, used for the current run of the game, and then check for any collisions, happening across a certain distance and direction we choose using raycasts. For our example we created a separate blueprint, which is a simple cylinder. This will the origin and direction for our raycast. If collisions happen, we would then pass the collision info in form of UV coordinates to the materials, and start drawing. In order to be able to get UV collision info, you will first have to go to Project Settings, search for "Support UV From Hit Results", and turn it on. This option is off by default, and when activated, the project needs to be restarted in order to function properly.

First we start by clearing from the BeginPlay function. In there, we clear the RT, create a material instance, set the RT parameter of the material, and create a copy of the RT, in order to keep what has been drawn previously.

<img width="1186" height="821" alt="image" src="https://github.com/user-attachments/assets/07d1259d-73a5-4a42-b543-cfb3af088491" />

With every event tick, we update the copy of the RT, in order to keep the older changes.

<img width="1337" height="510" alt="image" src="https://github.com/user-attachments/assets/fbb269d9-c804-4160-ba2d-a122936dac67" />

We then get the location of the blueprint we created earlier, and calculate the origin we want to cast from, as well as the direction we want to cast to.

<img width="1161" height="347" alt="image" src="https://github.com/user-attachments/assets/5c6c41f0-33e8-450a-b3c5-b47c04a49648" />

Then we perform the actual raycast, and pass over the collision info in terms of UV to the material instance, with the help of the setting we activated. 

<img width="1229" height="437" alt="image" src="https://github.com/user-attachments/assets/28ea8521-f907-49f7-b657-d14d4e62ef43" />

We then confirm what we did by calling "Draw Material" for our material instance, and ending the draw call.

<img width="1159" height="484" alt="image" src="https://github.com/user-attachments/assets/839a4d39-c9d5-47e5-8243-7406c1df6793" />