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
-----------------

Example :

BRANCH.vector(0, 0); // Vector2 type
BRANCH.vector(0, 0, 0); // Vector3 type
BRANCH.vector(0, 0, 0, 0); // Vector4 type

Stack of vector :
BRANCH.vector(0, 0, 0).vector(0, 10, 0).vector(10, 0, 0); // 3 points of vector3 type

```

## Create a triangle
```
scene.triangle($vector, string (optional), bool (optional))
scene.triangle(vector, id, forced)

$vector = Needy 3 points of vector3 type
Id = Id of the branch to get it later in your code
Forced = Replaces the existing object

return $mesh object ($mesh have $scene component)
-------------------

Exemple :

ver obj = scene.triangle(BRANCH.vector(0, 0, 0).vector(0, 10, 0).vector(10, 0, 0));

```

## Renderer the scene
```
scene.render()

OR

obj.render()

return $scene object
-------------------

Exemple :

scene.render();

OR

obj.render();

```
