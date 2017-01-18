Welcome to the branch.js wiki!


Clean it later ....

##Instantiate a new branch
```
BRANCH.init(parameters, id, forced);
BRANCH.init(object/function, string (optionnal), boolean (optionnal));

Example :

BRANCH.init(function() {
 this.el = document.getElementById('canvas');
 this.width = 400;
 this.height = 400;
});

OR

BRANCH.init({
 el: document.getElementById('canvas'),
 width: 400,
 height: 400,
});

---------------

Parameters = Exactly SAME parameters of THREE.WebGLRenderer or THREE.CanvasRenderer
Id = Id of the branch to get it later in your code
Forced = Replaces the existing object
```

