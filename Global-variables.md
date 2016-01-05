#Screen related
The below variables are related to the screen. The variables marked with a * should only be read. Changing them may result in an error.

***

###  Map Width*:
The _map.width_ variable is the horizontal size of the map (aka room).  
Example: `console.log(map.width); //Will return, for example, 800`  

###  Map Height*:
The _map.height_ variable is the vertical size of the map (aka room).  
Example: `console.log(map.height); //Will return, for example, 600`  

###  Camera X:
The _camera.x_ variable is the horizontal position of the camera on the map.  
Example: `console.log(room_actual.camera.x); //Will return, for example, 0`  

###  Camera Y:
The _camera.y_ variable is the vertical position of the camera on the map.  
Example: `console.log(room_actual.camera.y); //Will return, for example, 20`  

###  Camera Width*:
The _camera.width_ variable is the horizontal size of the camera (aka view).  
Example: `console.log(room_actual.camera.width); //Will return, for example, 800`  

###  Camera Height*:
The _camera.height_ variable is the vertical size of the camera (aka view).  
Example: `console.log(room_actual.camera.height); //Will return, for example, 600`  

###  Mouse X*:
The _mouse.x_ variable is the horizontal position of the mouse on the screen. It will vary from 0 to the camera's width.  
Example: `console.log(mouse.x); //Will return, for example, 0`  

###  Mouse Y*:
The _mouse.x_ variable is the vertical position of the mouse on the screen. It will vary from 0 to the camera's height.  
Example: `console.log(mouse.y); //Will return, for example, 200`  

###  Mouse Pressed:
The _camera.pressed_ variable represents whether the mouse is pressed.  
Example: `console.log(mouse.pressed); //Will return, for example, true`  

###  Game FPS*:
The _gameFPS_ variable returns the current rate of frames per second, of the game.  
Example: `console.log(gameFPS); //Will return, for example, 60`  

###  Room Actual*:
The _room_actual_ variable returns a reference to the current room.  
Example: `room_actual.camera.x = 50; //Will set the camera horizontal position to 50`  

#Global variables
_global_ is an object made specially to store variables which can be accessed from any object and remain there even if the room changes. You can access any global variable by `global.variableName`.

***

At the moment, there aren't any native global variables, but you can already create your own.