# Not-Prune Example
---
If you would like to only specify the fields you do not want included in the object, you can prefix each dot-notation property with a "!" symbol. This tells dotprune to keep everything but this property. You cannot combine Not-prunes with regular prunes. If a not-prune is specified, all regular prunes in the array will be ignored.


##### JavaScript
```js
var dotprune = require('dotprune');

// define an array of objects to prune
var obj = [
    {
        id : 1,
        name : "Jack Shepard",
        groups : [
            {
                id : 1,
                name : "survivors",
                station : {
                    id : 2,
                    name : "swan",
                    description: "the swan"
                }
            },
            {
                id : 2,
                name : "chosen ones",
                station : {
                    id : 5,
                    name : "temple",
                    description: "the temple"
                }
            }
        ]
    },
    {
        id : 3,
        name : "Ben Linus",
        groups : [
            {
                id : 3,
                name : "others",
                station : {
                    id : 20,
                    name : "others camp",
                    description: "the others camp"
                }
            }
        ]
    }
];

// call the prune function and pass an array of properties to keep
var pruned = dotprune.prune(obj, ['!name','!groups.station']);
console.log(JSON.stringify(pruned, null, '  '));

```

##### Output
```js
[
  {
    "id": 1,
    "groups": [
      {
        "id": 1,
        "name": "survivors"
      },
      {
        "id": 2,
        "name": "chosen ones"
      }
    ]
  },
  {
    "id": 3,
    "groups": [
      {
        "id": 3,
        "name": "others"
      }
    ]
  }
]
```