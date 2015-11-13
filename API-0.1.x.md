#### `dotprune.prune`( `collection`, `fields`, [`perserve`] )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection to prune.
* `fields` [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of paths to keep or not keep. Can use dot notation (i.e. `['!name.value']` or `['name.value', 'name.id']`)
* [`perserve=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Create a pruned copy of the object instead of pruning it in place

---

#### `dotprune.circular`( `collection`, [`replacement`] )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection in which to replace circular references.
* [`replacement="[Circular]"`] [`*`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects) - The value to use as a replacement. If `replacement` is a function it will be passed the circular object and its return value will be used as the replacement

---

#### `dotprune.deepPluck`( `collection`, `path` )

* `collection` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the collection to perform a deep pluck on.
* `path` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - A string representation of the path to pluck. Array index and dot notation are supported.