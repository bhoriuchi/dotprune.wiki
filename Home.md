# dotprune
---
dotprune is a simple tool that allows you remove unwanted properties from javascript objects. The tool supports removal of deep properties using a dot notation string that defines the path to the property you want to keep or remove. By default dotprune removes properties from the object that is passed to it, but can also perform a non-destructive prune by first cloning the object using the method [.clone(object, isDeep)](https://lodash.com/docs#clone) from the [lodash](https://lodash.com) module.

[Change Log](https://github.com/bhoriuchi/dotprune/wiki/Change-Log)

# Usage
---
* [Install](https://github.com/bhoriuchi/dotprune/wiki/Install)