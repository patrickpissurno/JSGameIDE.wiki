There are five types of components: Sprite, [Object](https://github.com/patrickpissurno/JSGameIDE/wiki/Objects), Room, Script and Audio. Those are the pieces that you'll be using to create your game. So, first, let's take a look at them.

### Sprites
Sprites are the Images that you use on your game.

![The Edit Sprite Window](http://i.imgur.com/Sw6OJvj.gif)

Each sprite may have one or more frames, ie, you can have multiple images in one sprite (which helps when working with animations). To create a new sprite, just go to the [Toolbar](https://github.com/patrickpissurno/JSGameIDE/wiki/Learning-the-interface) > Add > Sprite. Then, double click it in the [Components View](https://github.com/patrickpissurno/JSGameIDE/wiki/Learning-the-interface) and the Edit Sprite Window should appear. Sprites work like an array. For example, let's assume that I have an sprite called *spr_playerWalking* and I want to get its amount of frames. I'll do something like this:
```javascript
//Frame amount
console.log(spr_playerWalking.length);

//Access the frame number #1 (zero based index)
console.log(spr_playerWalking[1]);
```

### Objects

[Objects](https://github.com/patrickpissurno/JSGameIDE/wiki/Objects) are the most important part of the game.

To be continued.