# Event Driven Applications
### EventEmitter
* Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called
* import with `const EventEmitter = require('events');`
* create new emitter with `const name = new EventEmitter();`
* create event listener using for this new Emitter with `name.on('call', func)`. With this event listener it will run the function func when it here 'call' being emitted.
* The way you call this event listener is by using `name.emit('call')`

#### What is EDD?
Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision. 
