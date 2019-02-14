## Middleware
- Middleware functions have access to the request object and the response object (req,res), and the next middleware function
- Middleware is executed in the order it is written
- Third Party middleware: [Express Middleware](http://expressjs.com/en/resources/middleware.html)
- body-parser
- cookie-parser
- express-session
###  Express Router
- .use - apply it express.Router() to a section of your site
- .get - route with parameters
- .param - validate parameters
- app.route rather than express.Router()
- Use express.Router() multiple times to define groups of routes
- Apply the express.Router() to a section of our site using app.use()
- Use route middleware to process requests
- Use route middleware to validate parameters using .param()
- Use app.route() as a shortcut to the Router to define multiple requests on a route