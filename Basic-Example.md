# Basic Example
---
In this example, the developer wants to only keep certain fields of particular object and have all other fields removed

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
var pruned = dotprune.prune(obj, [ 'id', 'name', 'groups.name', 'groups.station' ]);
console.log(JSON.stringify(pruned, null, '  '));

```

##### Output
```js
[
  {
    "id": 1,
    "name": "Jack Shepard",
    "groups": [
      {
        "name": "survivors",
        "station": {
          "id": 2,
          "name": "swan",
          "description": "the swan"
        }
      },
      {
        "name": "chosen ones",
        "station": {
          "id": 5,
          "name": "temple",
          "description": "the temple"
        }
      }
    ]
  },
  {
    "id": 3,
    "name": "Ben Linus",
    "groups": [
      {
        "name": "others",
        "station": {
          "id": 20,
          "name": "others camp",
          "description": "the others camp"
        }
      }
    ]
  }
]
```