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
> * Example:
> > from  flask import Flask
> > app = Flask(__name__)

