All the properties of a given object are accessed by `this.propertyName`.

####  X:
The _x_ property is the horizontal position of the given object, in the screen.  
Example: `this.x = 10;`

####  Y:
The _y_ property is the vertical position of the given object, in the screen.  
Example: `this.y = 20;`

####  Width:
The _width_ property is the horizontal size of the given object, in the screen. If the object has a sprite, it will automatically be defined to its width. Otherwise it will be defined to zero.  
Example: `console.log(this.width); //Will return, for example, 32.`

####  Height:
The _height_ property is the vertical size of the given object, in the screen. If the object has a sprite, it will automatically be defined to its height. Otherwise it will be defined to zero.  
Example: `console.log(this.height); //Will return, for example, 64.`

####  Hspeed:
The _hspeed_ property is the horizontal speed, per frame, of the given screen.  
(Right is positive, left is negative)  
Example: `this.hspeed = 2;`

####  Vspeed:
The _vspeed_ property is the vertical speed, per frame, of the given screen.  
(Down is positive, up is negative)  
Example: `this.vspeed = -2;`

####  Sprite:
The _sprite_ property is the main sprite (picture) of the given object.  
Example: `this.sprite = spr_enemy;`  
Example 2: `drawSprite(10,20,spr_player[0]); //Will draw the frame 0 of spr_player`  

####  Sprite Length:
The _sprite.length_ property is the number of frames in the sprite of a given object.  
Example: `console.log(this.sprite.length); //Will return, for example, 3`  

####  Image Index:
The _imageIndex_ property is the current frame of the sprite of an instance.  
Example: `console.log(this.imageIndex); //Will return, for example, 2`  

####  Image Speed:
The _imageSpeed_ property is the current animation speed of an instance.  
Example: `console.log(this.imageSpeed); //Will return, for example, 1`  
PS: If the speed is negative the animation will run backwards.  

####  Alpha:
The _alpha_ property is how transparent this instance will draw its sprite.  
Example: `this.alpha=0.5; //The autoDraw will draw this instance with 50% opacity`  
PS: The alpha values range is from 0 to 1.  

####  Angle:
The _angle_ property is how much rotated this instance will draw its sprite.  
Example: `this.angle=90 //The autoDraw will draw this instance with a 90 degrees rotation to the right`  
PS: The angle unit is degrees and its range is from 0 to 360.  

####  Auto Draw:
The _autoDraw_ property is a boolean which represents whether the given object should automatically draw itself.  
(True by default)  
Example: `this.autoDraw = false;`  