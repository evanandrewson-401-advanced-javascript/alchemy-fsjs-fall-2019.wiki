* Routing refers to how an application’s endpoints (URIs) respond to client requests.
* You define routing using methods of the Express app object that correspond to HTTP methods.
* Routing methods can have more than one callback function as arguments, but you need to use next().
* There is a special routing method, app.all(), used to load middleware functions at a path for all HTTP request methods.
* Route paths, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.