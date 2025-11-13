# Overview
The settings menu allows the player to customize their experience while also providing a way to navigate through the application. 
Below you can find a quick video showcasing the way it works as of the alpha build.

https://github.com/user-attachments/assets/f5c3e20e-ff5d-4198-98d6-89bf9dde4159

# How it works

Pressing the <img width="29" height="30" alt="VR_Menu_Button_White" src="https://github.com/user-attachments/assets/0c2a88ea-c1df-45d6-a3e6-98d7c3585ca2" /> (menu) button on the controller enables the UI.

It is a **handheld menu** on the left controller, meaning that you can interact with it using the right controller.

- Point at the menu
- RT( Right trigger ) to select or press
- RG ( Right grip ) to drag sliders

Once the modifications are satisfactory, use the RT to press the " Save changes " button. This will apply everything to both your current session and the settings file in your disk.

# Development process

The settings menu consists of UMG front end and blueprints backend. 

Front-end: Adds the tabs, buttons and some surface connections between them, such as switching a tab when its button is pressed, or making sliders change value when being dragged
Back-end: Adds functionality to buttons, such as the movement speed changing when the slider value gets modified or the settings being saved when the respective button gets pressed


