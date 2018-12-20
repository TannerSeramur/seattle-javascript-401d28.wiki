# Async Notes
### async vs sync
When you execute something synchronously, you wait for it to finish before moving on to another task. When you execute something asynchronously, you can move on to another task before it finishes.

## Node File system
#### const fs = require(‘fs’)
* use ‘fs.readFile’ to read a file
* use ‘fs.writeFile’ to add content to a file
* both these use a call back that needs to take in a err and data parameter and then return data endless a err is caused

## Callbacks
* Callbacks are just the name of a convention for using JavaScript functions. 
* if a function requires a function to be passed in as a parameter then we call that the callback. 
