Sprites are a [Component](https://github.com/patrickpissurno/JSGameIDE/wiki/Component-Overview)-type of the IDE.

Sprites are the Images that you use on your game and each sprite may have one or more frames, ie, you can have multiple images in one sprite. Sprites work like arrays of frames.

## Sprite properties
### .length
The amount of images (frames) in a given sprite.
```javascript
//Frame amount of the sprite spr_playerWalking
console.log(spr_playerWalking.length);
```
### .width
The horizontal size of a given sprite.
```javascript
//Horizontal size of the spr_playerWalking
console.log(spr_playerWalking.width);
```
### .height
The vertical size of a given sprite.
```javascript
//Vertical size of the spr_playerWalking
console.log(spr_playerWalking.height);
```
## Usage examples
```javascript
//Access the frame #0 of spr_playerWalking
console.log(spr_playerWalking[0]);
```