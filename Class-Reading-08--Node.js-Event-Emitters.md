## EVETN EMITTERS

* Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.

* All objects that emit events are members of EventEmitter class. 

* When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously.

* By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object. To break this flow you can switch to asynchronous mode then we can use setImmediate() or process.nextTick() methods:

