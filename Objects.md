#Default properties
All the properties of a given object are accessed by `this.propertyName`.

***

###  X:
The _x_ property is the horizontal position of the given object, in the screen.  
Example: `this.x = 10;`

###  Y:
The _y_ property is the vertical position of the given object, in the screen.  
Example: `this.y = 20;`

###  Width:
The _width_ property is the horizontal size of the given object, in the screen. If the object has a sprite, it will automatically be defined to its width. Otherwise it will be defined to zero.  
Example: `console.log(this.width); //Will return, for example, 32.`

###  Width:
The _height_ property is the horizontal size of the given object, in the screen. If the object has a sprite, it will automatically be defined to its height. Otherwise it will be defined to zero.  
Example: `console.log(this.height); //Will return, for example, 64.`

###  Hspeed:
The _hspeed_ property is the horizontal speed, per frame, of the given screen.  
(Right is positive, left is negative)  
Example: `this.hspeed = 2;`

###  Vspeed:
The _vspeed_ property is the vertical speed, per frame, of the given screen.  
(Down is positive, up is negative)  
Example: `this.vspeed = -2;`

###  Sprite:
The _sprite_ property is the main sprite (picture) of the given object.  
Example: `this.sprite = spr_enemy;`

###  Auto Draw:
The _autoDraw_ property is a boolean which represents whether the given object should automatically draw itself.  
(True by default)  
Example: `this.autoDraw = false;`  

#Default methods
All the methods of a given object are accessed by `this.methodName(arguments)`.

***

###  Destroy:
The _destroy_ method can be called if you want to destroy an instance.  
Example 1: `this.destroy(); //Destroy the object which ran the code`  
Example 2: `instance.destroy(); //Destroy the object of the "instance" variable`

#Events
All the programmable events of any object. You can find them just by double clicking any object, in the IDE.

***

###  Create:
The _create_ event is called when any object instance is created. This event is executed only once.  

###  Update:
The _update_ event is called every frame. The main usage of this event is to do the mechanics, in general.

###  Draw:
The _draw_ event is called every frame, after the update event. The main usage is to do the drawings.  
_Observation: The automatic draw runs before the draw event._  

###  Key Pressed:
The _keyPressed_ event is called when any key of the keyboard is pressed. This event returns the variable _event_, which is used to determine which key has been pressed.  
Example: `if(event.keyCode == vk_enter){this.score += 1;}`

###  Key Released:
The _keyReleased_ event is called when any key of the keyboard is released. This event returns the variable _event_, which is used to determine which key has been released.  
Example: `if(event.keyCode == vk_enter){console.log("Enter was released!");}`