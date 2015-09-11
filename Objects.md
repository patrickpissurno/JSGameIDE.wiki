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

###  Height:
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
Example 2: `drawSprite(10,20,spr_player[0]); //Will draw the frame 0 of spr_player`  

###  Sprite Length:
The _sprite.length_ property is the number of frames in the sprite of a given object.  
Example: `console.log(this.sprite.length); //Will return, for example, 3`  

###  Image Index:
The _imageIndex_ property is the current frame of the sprite of an instance.  
Example: `console.log(this.imageIndex); //Will return, for example, 2`  

###  Image Speed:
The _imageSpeed_ property is the current animation speed of an instance.  
Example: `console.log(this.imageSpeed); //Will return, for example, 1`  
PS: If the speed is negative the animation will run backwards.  

###  Alpha:
The _alpha_ property is how transparent this instance will draw its sprite.  
Example: `this.alpha=0.5; //The autoDraw will draw this instance with 50% opacity`  
PS: The alpha values range is from 0 to 1.  

###  Angle:
The _angle_ property is how much rotated this instance will draw its sprite.  
Example: `this.angle=90 //The autoDraw will draw this instance with a 90 degrees rotation to the right`  
PS: The angle unit is degrees and its range is from 0 to 360.  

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

###  Mouse Pressed:  
The _mousePressed_ event is called when someone presses the mouse over the object.  
Example: `this.imageIndex +=1;`  

###  Mouse Released:  
The _mouseReleased_ event is called when someone who pressed the mouse (over the object) releases it.  
Example: `console.log("You just released me :D");`  

###  Destroy:  
The _destroy_ event is called one frame after someone calls the _destroy_ method of a instance. After the execution of this event, the instance is permanently deleted.  
Example: `console.log("I died :(");`  