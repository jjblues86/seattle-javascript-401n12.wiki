## router.param(name, callback)

* Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function.

## The parameters of the callback function are:

* req, the request object.
* res, the response object.
* next, indicating the next middleware function.
* The value of the name parameter.
* The name of the parameter.

* Unlike app.param(), router.param() does not accept an array of route parameters.

* Param callback functions are local to the router on which they are defined.

* The behavior of the router.param(name, callback) method can be altered entirely by passing only a function to router.param(). This function is a custom implementation of how router.param(name, callback) should behave - it accepts two parameters and must return a middleware.

## Mongoose Middleware

* Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.

## Types of Middleware(Mongoose)

* document middleware - In query middleware functions, this refers to the query.
* model middleware - In model middleware functions, this refers to the model.
* aggregate middleware - 
* query middleware.

