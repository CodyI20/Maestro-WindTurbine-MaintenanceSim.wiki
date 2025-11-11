
https://github.com/user-attachments/assets/f8de04e4-97f0-41b0-a44b-d81c606978f4

# Introduction
To always have the instruments to be used close to you, a belt was implemented.<br>
This was not just a quality of life decision, but also a safety measure, in case the item got dropped or were thrown away.<br>
It would serve as a point of return, whenever the instruments were unbound from the belt and the hands.

# Setup
The belt functionality itself was added to the VR Character.<br>
Though it would have been better to make it a seperate component in hindsight, it's still alright to keep the there,<br>
since it is very much tied to the interactions and events the character holds.<br>
To simplify gathering all the valid instruments, a tag was added called "Simulation.BeltTool".<br>
With this, the available slots are then filled up with items from BeginPlay, until all are occupied.

<img width="286" height="216" alt="image" src="https://github.com/user-attachments/assets/cb328509-2ddf-48e3-aa19-1feeae0ecffa" />

# Belt & Item Slots
Scene Components would serve as reference points for location and rotation, for both the slots and the belt.<br>
To rotate all objects uniformly, the only the belt was made to rotate,<br>
when the minimum degrees for application have been reached.<br>
As children of the belt, the item slots themselves, and as such the items that are tied to them, would rotate as well.<br>
The code handling the items slots was of course made so that any number of item slots<br>
would be compatible to be attached to the belt.

<img width="507" height="73" alt="image" src="https://github.com/user-attachments/assets/e953c4e9-f7c6-4310-90f2-8822751e9862" />

# Belt Rotation
To prevent the feeling of the belt being stuck to the head instead of the hip, a boundary was set,<br>
that needs to be crossed in order for the rotation to happen.<br>
This means that the character first needs to have a difference of 60° for example, before the belt starts adjusting<br>
its rotation to be aligned with the characters orientation once more.<br>
To achieve this, the rotator node was used to calculate the rotation difference in degrees. 

<img width="900" height="360" alt="image" src="https://github.com/user-attachments/assets/8ad43b7c-e8d3-4e17-8079-e28bb1a84393" />

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/eb103225-3c84-4e56-827d-c80b85f94232" />

# Physics based Slot Items
To increase immersion, the items fixed onto the belt would have physics enabled.<br>
This however, means that those items could not be simply made children of the slots,<br>
as they would simply fall off, without holding the position.<br>
The solution for this applied, was to reapply the position in blueprint,<br>
whenever it turned out to be different than what is expected.<br>
There are more issues related to that decision though, as belt items would then also rotate while still attached as well.<br>
By changing the friction values, as well as the mass, based on if the item was bound or not, this problem was prevented.

<img width="1028" height="385" alt="image" src="https://github.com/user-attachments/assets/688b8929-9de0-4f98-b54a-b0e57564100b" />

# Resetting Slot Items
When an item is unbound from the belt, and no hand is holding onto it anymore, a timer starts running.<br>
After running out, all values that describe the current state of that belt object are reset,<br>
and the position is held onto once more.

<img width="1257" height="379" alt="image" src="https://github.com/user-attachments/assets/4babd89a-59e3-40f3-b966-b7af9572780f" />

<img width="950" height="238" alt="image" src="https://github.com/user-attachments/assets/e9da822e-394d-44f7-a4c7-f7f2be66d781" />

