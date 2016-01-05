All the programmable events of any object. You can find them just by double clicking any object, in the IDE.

####  Create:
The _create_ event is called when any object instance is created. This event is executed only once.  

####  Update:
The _update_ event is called every frame. The main usage of this event is to do the mechanics, in general.

####  Draw:  
The _draw_ event is called every frame, after the update event. The main usage is to do the drawings.  
_Observation: The automatic draw runs before the draw event._  

####  Key Pressed:  
The _keyPressed_ event is called when any key of the keyboard is pressed. This event returns the variable _event_, which is used to determine which key has been pressed.  
Example: `if(event.keyCode == vk_enter){this.score += 1;}`  

####  Key Released:  
The _keyReleased_ event is called when any key of the keyboard is released. This event returns the variable _event_, which is used to determine which key has been released.  
Example: `if(event.keyCode == vk_enter){console.log("Enter was released!");}`  

####  Mouse Pressed:  
The _mousePressed_ event is called when someone presses the mouse over the object.  
Example: `this.imageIndex +=1;`  

####  Mouse Released:  
The _mouseReleased_ event is called when someone who pressed the mouse (over the object) releases it.  
Example: `console.log("You just released me :D");`  

####  Destroy:  
The _destroy_ event is called one frame after someone calls the _destroy_ method of a instance. After the execution of this event, the instance is permanently deleted.  
Example: `console.log("I died :(");`  