* router.param(name, callback) Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function.
* Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.
* Pre middleware functions are executed one after another, when each middleware calls next.
* If any pre hook errors out, mongoose will not execute subsequent middleware or the hooked function. 
* Middleware execution normally stops the first time a piece of middleware calls next() with an error. However, there is a special kind of post middleware called "error handling middleware" that executes specifically when an error occurs.
*