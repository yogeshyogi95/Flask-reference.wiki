# Introduction to Flask
* Flask has 3 main dependencies and all these comes from Werkzeug
> * Routing
> * Debugging
> * WSGI(Web Server Gateway Interface)
* All Flask applications must create an application instance i.e app
* How to create the application instance?
> * Using the Flask class and by sending the __name__ as the argument to Flask class constructor
> * Why Do we send it?
> > * Because it allows the application instance to locate other files or modules such as templates, static file etc
* What are routes and View functions?
> * application instance needs to know what functions to run for each route requested by client
> * So it keeps a mapping of URL to functions
> * the association between URL and functions is handled by app.route decorator
> * This decorator registers or encapsulates the function to special URL
> * the mapping of the URL and function is maintained in a dictionary called app.url_map




