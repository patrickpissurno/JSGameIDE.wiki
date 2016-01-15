#Drawing related
The below functions are used to do drawing related stuff. These functions should only be called inside a _draw_ event.

***

###  Screen Clear:
The _screen_clear_ function is used to clean the canvas.  
Example: `screen_clear();`

###  Draw Text:
The _drawText_ function is used to draw a _string_ into the canvas.  
Example: `drawText(x, y, string); //Draws the variable "string", in the position (x,y)`

###  Draw Sprite:
The _drawSprite_ function is used to draw a _sprite_ into the canvas.  
Example: `drawSprite(x, y, spr); //Draws the variable "spr", in the position (x,y)`  

###  Draw Sprite Extended:
The _drawSpriteExt_ function is used to draw a _sprite_ into the canvas with more options.  
Example:
```javascript
//Draws the frame "id" of the sprite "spr", in the position (x,y), with a
//custom angle (in degrees) and a scale of scaleX and scaleY (where 1 is
//the default value).
drawSpriteExt(x, y, width, height, spr[Math.round(id)], angle, scaleX, scaleY);
```
PS: The _width_ and _height_ parameters are necessary and must be equals to the sprite ones (otherwise you might expect alignment bugs).

###  Draw Set Alpha:
The _draw_set_alpha_ function is used to set the opacity that the _draw functions_ will use to draw.  
Example: `draw_set_alpha(0.4); //Sets the drawing alpha to 40%`  

#Instance related
The below functions are used to do instance related stuff. These functions could be called inside any event.

***

###  Instance Create:
The _instance_create_ function is used to instantiate an _object_. This function returns a reference to the instance.  
Example 1: `instance_create(x,y,obj_player); //Instantiates the object "obj_player", in the position (x,y)`  
Example 2: `this.myPlayer = instance_create(x,y,obj_player);`  

###  Check Collision Object:
The _check_collision_object_ function is used to check whether a instance is colliding with any of the instances of an _object_. This function performs an action each time a instance is hit.  
Example:
```
//Checks the collision between this instance and all the instances of the
//object "o_enemy", then destroys the instance (who collided)  and adds 1
//to the "global.score" variable for each instance who collided.
check_collision_object(this,"o_enemy",function(i)
{
    room_actual.o_enemy[i].destroy();
    global.score++;
});
```

#Room related
The below functions are used to do room related stuff. These functions could be called inside any event.

***

###  Room Goto:
The _room_goto_ function is used to change from the current room, to another one.  
Example: `room_goto(r_lvl2); //Changes, from the current room, to the room "r_lvl2"`  

###  Room Go Back:
The _room_goback_ function is used to change from the current room, to its previous.  
Example: `room_goback(); //Changes the room to, for example, "r_lvl1"`  

#Math related
The below functions are used to do math related stuff. These functions could be called inside any event.

***

###  Floor:
The _Math.floor_ function is used to round down a number.  
Example: `Math.floor(1.9); //Will return 1`  

###  Round:
The _Math.round_ function is used to round a number to its nearest integer.  
Example 1: `Math.round(1.7); //Will return 2`  
Example 2: `Math.round(1.4); //Will return 1`  

###  Ceil:
The _Math.ceil_ function is used to round up a number.  
Example: `Math.ceil(1.1); //Will return 2`  

###  Random Range:
The _randomRange_ function is used to generate a random number between two values.  
Example: `randomRange(0,10); //Will return a number between 0 and 10`  

###  Abs:
The _Math.abs_ function is used to remove the signal of a number.  
Example: `Math.abs(-10); //Will return 10`  

###  Sign:
The _Math.sign_ function is used to return the signal of a number.  
Example: `Math.sign(-194); //Will return -1`  