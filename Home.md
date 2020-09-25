
	* Flask has 3 main dependencies and all these comes from Werkzeug



		* Routing
		* Debugging
		* WSGI
	* All Flask applications must create an application instance i.e app


	* How to create the application instance?

		* Using the Flask class and by sending the __name__ as the argument to Flask class constructor
		* Why Do we send it?

			* Because it allows the application instance to locate other files or modules such as templates, static file etc.
		* Example:
            from  flask import Flask            app = Flask(__name__)	* What are routes and View functions?

		* application instance needs to know what functions to run for each route requested by client
		* So it keeps a mapping of URL to functions
		* the association between URL and functions is handled by app.route decorator
		* This decorator registers or encapsulates the function to special URL
		* the mapping of the URL and function is maintained in a dictionary called app.url_map
	* How variables are handled in URL?

		* It is efficient to send the variable such as for example, user in the URL to serve the web page specific to user
		* Usage: @app.route('/user/<string:username>') and the variable username is passed to the view function as an argument to be sent to templates
	* How to start a Flask Development Web server?

		* Flask contains a native Development Web server which can be started by command: flask run
		* This command looks for the python script which contains the application instance.
		* The python script to be looked has to be stored in a environment variable called FLASK_APP
	* What do you mean by Debug Mode?

		* Flask contains a mode called Debug mode which offers two modules of the development server called "reloader" and "debugger"
		* reloader means whenever code is being modified, the development server auto restarts.
		* debugger means whenever there is an unhandled exceptions arise, it displays a debug window on the web browser
		* to set the Debug mode , set the environment variable FLASK_DEBUG=1
		* also can be set in the code. app.run(debug=True)
	* What are the different types of flask command line tools?

		* flask shell : starts a python shell session in the context of the application
		* flask run --with-threads : by default flask run does not support any sort of concurrency. But this can be changed with this command.
		* flask run --host=0.0.0.0 : host option tells the web server, what network it should listen to for client requests
		* many more options like --reload, --no-reload, --debugger etc
	* What do you mean by application and request contexts?

		* When flask receives a request from client, it needs to make certain objects accessible to view functions such as request etc.
		* but manually cannot send it as an argument, as it allows cluttering.
		* So, Flask uses contexts to temporarily make certain objects globally accessible for each request threads without interfering with other client threads.
		* For each threads, request object is made global. Not the other way around.
		* application context contains two variables called "current_app" and "g" to be given to view functions

			* current_app: application instance of current application
			* g : this is the object application use for temporary storage during handling a request.
		* request context contain two variables called "request" and "session"

			* request: contains the HTTP Request Data
			* session: dictionary the application can use to store values that are remembered between requests
		* flask activates application context and request context before sending a request to application and removes them after the request is handled.
	* What are request hooks?  

		* Useful to execute some code before or after each request is processed
		* these request hooks are implemented as decorators namely

			* @before_request
			* @before_first_request
			* @after_request
			* @teardown_request



