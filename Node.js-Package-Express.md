## Express

Fast, unopinionated, minimalist web framework for node.  (https://www.npmjs.com/package/express)  It makes it easier to handle requests and implement routing. 

**request** - an object holding properties that describe the request made to the server.

**request.params** - the parameters supplied by the request (note, there may not be any)

**route** - the portion of the URL that describes a unique path to a specific resource.  For example, for "http://myserver.com/api/food", the route would be "/api/food"

**.listen(_port, callback_)** - defines the port an express instance is listening on. The callback is called when the listener has been successfully activated and is listening.





