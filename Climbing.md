# Prototype

https://github.com/user-attachments/assets/452ee789-f7b8-4eaa-9592-618f649b278f

Working climbing mechanic in VR

# Setup (VRE)

To not have to implement such a mechanic in VR from the ground up, we decided to add the VR Expansion Plugin to our project. Amongst features like a keyboard/mouse controlled VR-Character, it also added climbing to both desktop and VR controls. Setting up the plugin had it's challenges too though, which resulted in multiple days, spent on research and testing, in order to make it work properly. In the end, we we're able to make it work, by doing the following steps:

1. Copy the plugins from the VRE-Template project into your project, build them and activate them
2. Copy the project settings from the VRE-Template, and replace them with yours
3. Migrate the VRE folder from the VRE-Template into your project, by right-clicking on the folder -> Migrate
4. (In case controls don't work) Add "VREInputMappingContext" to the "Enhanced Input Settings"

After having the plugin up and running, the next task would be to tweak the VR Character code according to our needs.

# Tweaking Climb Mechanic

Our goal was to have the player be stuck on a height, from which one could then do the maintenance from. Since the player is supposed to also search the wind turbine wing for the maintenance spot first, it should also be possible for them to climb down the wing. To keep it realistic, they would not be able to climb themselves up again however. This summarizes the requirements as follows:

1. Deactivate Movement, except for Climbing and Head-Movement (HMD)
2. Turn off Gravity for VRCharacter
3. Add air-friction, to make it feel less floaty
4. Prevent Character from catapulting themselves by use of velocity from climbing
5. Add logic to stop player from climbing to high

## Deactivating Movement

This was easily done, since a bool already existed, (de)activating movement for the VRCharacter.

## Turn off Gravity & add Air Friction

Inside the blueprint of BP_VRCharacter, I added a braking friction of 8.0 to the Character Settings, turning on "Use Separate Braking Friction" (Sections: "Character Movement: Flying", "Character Movement: Jumping / Falling"), and also turning off all gravity settings (Section: Physics). Same value was inserted into "Braking Decelaration: Flying" (Section: "Character Movement: Flying"), to "Falling Lateral Friction" (Section: "Character Movement: Jumping / Falling"), and to "Braking Friction", activating "Use Separate Braking Friction", and setting "Gravity Scale" to 0.0 (Section: "Character Movement (General Settings)".

## Prevent catapult velocity

To prevent the player from catapulting themselves high up, instead of climbing it up the way it's supposed to be, blueprint code was added. It takes the velocity and multiplies it by a damping variable (usually 0.9), until it hits zero. This is only done for the Z-Axis, as the air friction settings from the previous section, also help prevent that for other axises. Additionally, it also allows for easier tweaking in the future, e.g. making the damping value increasingly lower, to give a feeling of building difficulty when climbing up. This would then be executed inside the update function / event tick.

<img width="947" height="535" alt="image" src="https://github.com/user-attachments/assets/23a9ac32-8e55-49f0-8a4e-32bb0b36dc41" />

## Cap climbing height

The player should only be allowed to climb up a certain local height. For that, some more blueprint code was added. A current height is being updated as the character progressively climbs down. The code checks whether the character is higher up than the current height value, and if so, slides the player down towards the last saved height, in case the hands are not holding on to something. 

<img width="1301" height="493" alt="image" src="https://github.com/user-attachments/assets/46b405d9-4bda-43aa-896d-3b4188933d76" />
<img width="1073" height="512" alt="image" src="https://github.com/user-attachments/assets/0f40446b-81ca-4b01-b39b-55e32e97a199" />
<img width="841" height="295" alt="image" src="https://github.com/user-attachments/assets/f897b8e9-2e29-488f-b817-ceaf0d21cc2f" />

## Max height and pulling up functionality

A fail safe had to be implemented, in case the player accidentally climbs lower than the expected spot. To make it realistic, we decided to have the player pulled up, instead of them having to climb back. This new action was mapped for a single button (Oculus: Right Controller, A button), which toggles this action. To prevent the player from being pulled up into infinity, a max height was also added to the climbing functionality. This variable is set based on the height the player starts at, meaning the start height = max height.

<img width="1109" height="324" alt="image" src="https://github.com/user-attachments/assets/a733f4b6-3dce-4a0e-9b29-0295c6da88ef" />