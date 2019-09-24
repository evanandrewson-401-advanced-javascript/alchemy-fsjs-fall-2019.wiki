* Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.
* Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle.
*Middleware functions can perform the following tasks:
1. Execute any code.
2. Make changes to the request and the response objects.
3. End the request-response cycle.
4. Call the next middleware function in the stack.
* You can bind middleware with app.use(). If no path is specified, the function is called for every request. If a path is specified it only fires for http requests with that path.