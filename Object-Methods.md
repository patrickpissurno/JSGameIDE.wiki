All the methods of a given object are accessed by `this.methodName(arguments)`.

####  Destroy:
The _destroy_ method can be called if you want to destroy an instance.  
Example 1: 
```javascript
this.destroy(); //Destroy the object which ran the code
```  
Example 2: 
```javascript
instance.destroy(); //Destroy the object of the "instance" variable
```

####  Draw Self:
The _drawSelf_ method can be called if you want to programatically call the autoDraw of a instance.  
Example 1: 
```javascript
this.drawSelf(); //Calls the auto draw of the object which ran the code
```  
Example 2: 
```javascript
instance.drawSelf(); //Calls the auto draw of the object in the "instance" variable
```