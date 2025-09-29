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

