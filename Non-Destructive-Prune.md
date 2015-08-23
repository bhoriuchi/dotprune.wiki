# Non-Destructive Prune
---
By default, dotprune removes properties from the object passed to it. If you do not want the source object to be modified you can either clone a copy before passing it to dotprune or specify the non-destructive option in the prune function


##### Example
```js
var dotprune = require('dotprune');

// the third argument is a boolean that tells dotprune to prune a clone
var prunedClone = dotprune.prune(obj, [ 'field1', 'field2.subfield1'], true);
```