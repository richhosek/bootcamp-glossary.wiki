## Express

Fast, unopinionated, minimalist web framework for node.  (https://www.npmjs.com/package/express)  It makes it easier to handle requests and implement routing. 

**request** - an object holding properties that describe the request made to the server.

**request.params** - the parameters supplied by the request (note, there may not be any)

**route** - the portion of the URL that describes a unique path to a specific resource.  For example, for "http://myserver.com/api/food", the route would be "/api/food"

**parameter(s)** - part of a route prefixed by ":". For example, for the route "/api/food/:type/:color?" the elemtns ":type" and ":color?" are parameters, and ":color?", since it is followed by a "?" is an optional parameter. 

**.listen(_port, callback_)** - defines the port an express instance is listening on. The callback is called when the listener has been successfully activated and is listening.

**.get(_route, callback(req, res)_)** - defines a GET method on the express instance. It takes a route as its first parameter and a callback that accepts the request and response objects as its parameters and executes the callback when the route is matched to the request.

**.post(_route, callback(req, res)_)** - defines a POST method on the express instance. It takes a route as its first parameter and a callback that accepts the request and response objects as its parameters and executes the callback when the route is matched to the request.

**.use(_bodyParser_)** - Adds additional functionality to the express instance in the form of bodyParser package properties. 


