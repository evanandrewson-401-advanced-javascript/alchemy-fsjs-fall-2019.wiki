* Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.
* All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.
* By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.
* If we want to break that flow and switch to asynchronous mode then we can use setImmediate() or process.nextTick() methods.
* Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision.
* An Event Handler is a callback function that will be called when an event is triggered.
* A Main Loop listens for event triggers and calls the associated event handler for that event.
* EventEmitter has an emit method that we we use to trigger the event. 
* To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method.
* 