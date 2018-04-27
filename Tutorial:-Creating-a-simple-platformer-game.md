Hi! I am Patrick Pissurno and I'm also the creator of this IDE. Today I will teach you to create a simple platformer game, from the beginning. Hope you like it :D  

### Prerequisites:
Before we start developping some cool stuff we first need down download [the latest version of the IDE](https://github.com/patrickpissurno/JSGameIDE/releases/download/Update3-pre/JSGameIDE_Update3.1_Preview.zip) and, if you want to, [this assets pack](https://www.mediafire.com/?2vheyn7xv4dbaej).  

### First Step:
So, let's start! First open the IDE and create a new project. After, let's create some sprites.  
  1. For the player we'll need 2 (walking left and walking right).  
  2. We'll need another two for the enemy(walking left & walking right).  
  3. Then, we'll create another one to the ground.  
  4. Finally, we'll create one more sprite to the flag (the objective of the player).  

After creating all sprites rename them for something you would remember like: _spr_player_left, spr_player_right, spr_enemy_left, spr_enemy_right, spr_ground, spr_flag_.

### Second Step:
Well, we did it. We created all those sprites, but that's not all. Let's create the player object:  
![Creating the player object](http://i.imgur.com/r4YntVG.png)  
So, let's open the Create Event and define some variables:  
`this.jumped=false; //This will be used to control whether the player is jumping or not`  
  
Now it's the turn of the Key Pressed event:  
```javascript
switch(event.keyCode)
{
    case vk_left:
        this.hspeed=-4;
        break;
    case vk_right:
        this.hspeed=4;
        break;
    case vk_up:
        /*If the player is not jumping, then jump*/
        if(!this.jumped)
        {
            this.vspeed=-9;
            this.jumped = true;
        }
        break;
}
```
  
Everything that is pressed sometime will be released, so let's do it (Key Released):  
```javascript
switch(event.keyCode)
{
    case vk_left:
    case vk_right:
        this.hspeed=0;
        break;
}
```  
  
Well done, let's make the animation speed changes if the player is moving horizontally and stop if its hspeed reach 0:  
```javascript
/*Let's make the animation speed changes if the player is moving*/
this.imageSpeed = Math.sign(this.hspeed);
```
  
All right. To continue creating the player machanics we'll need first to create the ground object.  
  
### Third step:  
Let's create a new object and call it "o_ground" (or whatever you want, just don't name them with the same name of the sprite).  
![Creating the ground object](http://i.imgur.com/oamgqXc.png)  
  
All done, let's return to the player.
  
### Forth step:  
Back to the player and it's time to make the gravity! Let's add this to the update event:  
```javascript
/*Our OP gravity code*/
if(this.jumped)
{
    if(this.vspeed<10)
        this.vspeed+=0.4;
    check_collision_object(this,"o_ground",function(other)
    {
        if(this.jumped)
        {
            this.vspeed = 0;
            this.jumped = false;
        }
    });
}
```  
Now let's make the sprite change if you walk to the left or to the right (Update Event):  
```javascript
/*Let's make the sprite change if the direction changes*/
if(this.hspeed<0 && this.sprite!=spr_player_left)
    this.sprite=spr_player_left;
else if(this.hspeed>0 && this.sprite!=spr_player_right)
    this.sprite=spr_player_right;
```  
Time to test! Let's create a room called "r_lvl1", mark it as first and open up the room editor:

![Opening room editor](http://i.imgur.com/5Z1NQfN.png)  

Now, using the middle button of the mouse to navigate the room, create your first scenario:

![First time creating the scenario](http://i.imgur.com/Annjlyc.png)  
  
Before hiting the export and run button you'll need to open the Draw Event of the "r_lvl1" and make it clean the screen. So write this there: `screen_clear();`  
  
Let's test :D  
![It's working :P](http://i.imgur.com/gMpLnZY.png)  
  
Now we need to create the enemies MuahAHhauahauHau  
  
### Fifth Step:
Enemies are the coolest thing in the world, because a game without any dificulties easily becomes boring. Let's create another object called "o_enemy".  
  
![Enemies! Time to create :D](http://i.imgur.com/5uyXqZv.png)  
  
Let's make it walk and let's create a timer (Create Event):  
```javascript
this.hspeed=4;
this.timer = 90;
```  
  
Now let's go to the update event and make it change the direction when the timer is over:  
```javascript
if(this.timer>0)
    this.timer--;
else
{
    this.timer=90;
    this.hspeed*=-1;
}

if(this.hspeed>0 && this.sprite != spr_enemy_right)
    this.sprite = spr_enemy_right;
else if(this.hspeed<0 && this.sprite != spr_enemy_left)
    this.sprite = spr_enemy_left;
```  
  
Now let's go to the Create Event of the room r_lvl1 and define a global variable called score: `global.score = 0;`  
  
Ok, time to make the player detect collisions with it. Let's move to the player's Update Event:  
```javascript
/*Let's make it colide with the enemy*/
check_collision_object(this,"o_enemy",function(other)
{
	if(this.vspeed>0)
	{
		other.destroy();
		this.vspeed = -9;
		global.score+=1;
	}
	else
	{
		/*GAME OVER*/
		room_goto(r_lvl1);
	}
});
```  
  
Now let's draw the score, so that way we can see it (room r_lvl1 - Draw Event).  
`drawText(10,15, "Score: "+global.score);`  
  
Time to open up the room editor, create some enemies and test again! Here's my result:  
  
![It's getting better!](http://i.imgur.com/oXrg3jE.png)
  
### Sixth Step:  
So, we already created the main mechanics of the game, but we missed something! There must be a way to win, so let's create our flag object.  
![Creating our flag](http://i.imgur.com/qxmIu95.png)  
  
Then, let's create a win custom script:  
![Creating a script](http://i.imgur.com/2jaTs6Z.png)  
  
Open it up and hit the edit button. Now we'll program what is going to happen if someone wins.  
```javascript
function gameWin()
{
    alert("You won! Your score: "+global.score);
    room_goto(r_lvl1);
}
```  
  
Let's move to the player's Update Event again to program the collision with the flag:  
```javascript
/*Let's make it colide with the flag*/
check_collision_object(this,"o_flag",function(i)
{
    gameWin();
});
```  
  
Time to go back to the room editor, place the flag on the map and test again!  Here's my result:  
![We finished!](http://i.imgur.com/UMde4tH.png)
  
### Bonus:
Ok, that was pretty cool, but is so small! I wanna create something bigger...  
Oh yeah, now I'm going to make this 20% cooler. C'mon:  

Click in "Project >> Project Options" and then, change the map width to 1400. Hit ok and let's create a new script. Add the following there:  
```javascript
function updateCamera(_this)
{
    if(_this.x-room_actual.camera.width/2>0 && _this.x+room_actual.camera.width/2<map.width)
        room_actual.camera.x = _this.x-room_actual.camera.width/2;
}
```  
  
Now let's go back to the player's Update Event and add this there:  
```javascript
/*Updates the camera position*/
updateCamera(this);
if(this.x<=0 && this.hspeed<0)
    this.hspeed=0;
if(this.x+this.width >= map.width && this.hspeed>0)
    this.hspeed=0;
```  
  
Now let's just change the the _drawText_ line of the room "r_lvl1" that we did before:  
From this: `drawText(10,15, "Score: "+global.score);`  
To this: `drawText(room_actual.camera.x+10,room_actual.camera.y+15, "Score: "+global.score);`  
  
Finally it's time to go back to the room editor and finish the level (tip: use the middle button of the mouse to navigate through the room). Then, hit the Export and Run button and have fun :P  Here's my:  
![Added camera :P](http://i.imgur.com/e38dJD7.png)  
  
### Conclusion:  
Hope you enjoyed the tutorial. Hope you enjoyed my IDE. Feel free to create what you want with it. If you want to, just send me an email with what you did :P I'll be so happy playing your games. Good work, have fun.  
  
I'm not the author of this sprites, I just found them on Google. So, don't use them if you want to publish your game, just use as a placeholder.  
  
Assets: [https://www.mediafire.com/?2vheyn7xv4dbaej](https://www.mediafire.com/?2vheyn7xv4dbaej)  
Project: [https://www.mediafire.com/?n9daqv48xw8lh7o](https://www.mediafire.com/?n9daqv48xw8lh7o)