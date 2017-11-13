## Web Server

A Web Server is responsible for serving Web Content to Web Clients.

**server** - a machine and/or software that performs the duties of a Web Server

**client** - a device or browser that consumes the content of a Web Server

**http** - Hypertext Transport Protocol, the primary method of commnication between a Web Client such as a browser and a Web Server.

**request** - Information that is sent **to** the server

**response** - Information that is received **from** the server

**route** - a specific url or endpoint that points to a particular resource or service.

**routing** - redirecting the logic of a web server based on a route

**get** - a method of http that requests a certain resource (web page, image, service result, etc.) A GET does not have a body, all information about the request must be in the URL.

**post** - a method of http that sends information to the server (form submission, object creation, etc.) A POST method usually has a body that contains a payload of information in key/value pairs, or an object.

**body** - a portion of the request separate from the URL that serves as a container for the request's payload.

**url** - Universal Resource Locator, the "address" of the resource you are making a request to.

**endpoint** - the portion of a url without any parameters. For the url "http://myserver.com/api/food?type=cheese" the endpoint would be "http://myserver.com/api/food"

**api** - Application Programming Interface, for a web service, this is the collection of endpoints that make up the service.

**port** - a number after the server portion of a URL that specifies which port on the server to send the request. By default, web requests to go port 80, but if you specify a different port, you can run additional services or sites on the same IP address.

**IP address** - Internet Protocol Address, the four part numeric address that is unique to a web server on the public Internet. 
