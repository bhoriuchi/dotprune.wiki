#### `dotprune.prune`( `collection`, `fields`[, `perserve`] )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection to prune.
* `fields` [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of paths to keep or not keep. Can use dot notation (i.e. `['!name.value']` or `['name.value', 'name.id']`)
* [`perserve=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Create a pruned copy of the object instead of pruning it in place

Removes fields from an object using dot (.) and not (!) notation

#### `dotprune.circular`( `collection`[, `replacement`] )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection in which to replace circular references.
* [`replacement="[Circular]"`] [`*`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects) - The value to use as a replacement. If `replacement` is a function it will be passed the circular object and its return value will be used as the replacement

Replaces circular references in an object

#### `dotprune.deepPluck`( `collection`, `path` )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection to perform a deep pluck on.
* `path` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - A string representation of the path to pluck. Array index and dot notation are supported.

Creates an array of values plucked from a collection using dot and array notation

#### `dotprune.mergePush`( `target`, `source`[, `...sourceN`] )

* `target` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the object to merge into.
* `source` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the object to merge from.
* `sourceN` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - additional objects to merge from.

Merges two or more objects into the first and creates a union of array values instead of overwriting them

#### `dotprune.stringify`( `value`[, `replacer`[, `space`] )

* `value` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - value to stringify.
* `replacer` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - a function who's output will replace the value.
* `space` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - spacing.

Similar to JSON.stringify but with support for functions, dates, regular expressions, etc...