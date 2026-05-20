# Replacing funcs
You know how you can make const funcs? 
You can change the funcs
```JavaScript
myFunc.replace(function() {
  alert("replaced!") 
})
```
# Clearing funcs
You can clear funcs by using `myFunc.clear()`
Example:
```JavaScript
myFunc.clear() 
myFunc.run() // doesn't work it returns 0
```
# Save/Loading/Deleting Saves
To save something you do `myFunc.save(slotName //optional)` and to load you use `myFunc.load(slotName //optional)` also to delete use `myFunc.deleteSave(slotName //not optional)`
# Enabling/Disabling
## how to enable
To enable funcs do
```JavaScript
myFunc.enable() 
```
You can do a lot of stuff
## how to disable
```JavaScript
myFunc.disable()
```
## stuff you need to know
1. It's important
2. Its good