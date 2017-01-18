Welcome to the branch.js wiki!


Clean it later ....

## Instantiate a new branch
```
BRANCH.init(object/function, string (optionnal), boolean (optionnal));
BRANCH.init(parameters, id, forced);

Parameters = Exactly SAME parameters of THREE.WebGLRenderer or THREE.CanvasRenderer
Id = Id of the branch to get it later in your code
Forced = Replaces the existing object

return $branch object

--------------------

Example :

var app = BRANCH.init(function() {
 this.el = document.getElementById('canvas');
 this.width = 400;
 this.height = 400;
});

OR

var app = BRANCH.init({
 el: document.getElementById('canvas'),
 width: 400,
 height: 400,
});

```

## Update callback
```
app.update(function);
app.update(callback);

callback = Function called in update function

return $branch object

--------------------

Example :

app.update(function() {
 // app...
});

```

## Draw callback
```
app.draw(function);
app.draw(callback);

callback = Function called in drawfunction

return $branch object
--------------------

Example :

app.draw(function() {
 // app...
});

```

## Create new scene (camera is created in same time)
```
app.scene(string (optionnal), boolean (optionnal));
app.scene(id, forced);

Id = Id of the branch to get it later in your code
Forced = Replaces the existing object

return $scene object
--------------------

Example :

var scene = app.scene('myScene');

```

## Create a vector
```
BRANCH.vector(digit, digit, digit (optional), digit (optional));
BRANCH.vector(x, y, z, w);

x = position X
y = position y
z = position z
w = position w

return $vector object
```