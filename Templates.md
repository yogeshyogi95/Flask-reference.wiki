* What are Templates?
> * A file that contains the text of the response with placeholder variables for the dynamic parts that will be known only in the context of the request
* What is Rendering?
> * The process that replaces the variables with the actual values and returns a final response string
> * For rendering the templates, Flask uses Jinja2 templating engine
* How are variables used in the templates?
> * The variables which are sent as part of arguments to view functions can be used in the templates in this way {{ variable_name }}
> * The variables can be modified with filters which are added after the variable name with pipe character example: {{ name|capitalize }}
> * "safe" variable filter is used to display html code in templates
* How are control structures handled in templates?
> * If-else
> > `{% if condition %}
     code
{% else %}
    code
{% endif %}`
> * for loop
> > `{% for name in names %}
                code
            {% endfor %}`
> * Jinja2 also support macros which are similar to functions in python
> > `{% macro add(a,b) %}
                <p>{{ a+b }}</p>
            {% endmacro %}
            ------------
            -----------
            {% add(4, 5) %}`
> * macros can be stored in a standalone file called "macros.html" and can be imported
> * portions of the template code that need to be repeated can be stored in separate file common.html and can be included
> > `{% include 'common.html' %} `
* What is Template inheritance?
> * base templates create blocks that can be overridden by the derived templates
> * "extends" means derives from that html file
> * when a block has some content in both base and derived template, the content from the derived template is used
> * with in that block derived template can call super() to reference the contents of the block in the base template
* How are custom error pages are handled?
> * Custom handlers for the errors such as 404, 500 etc are given by app.errorhandler
> * Error handlers can return a response like view functions but they also need to return the numeric error status code
* How are links to other webpages handled in templates?
> * Links to other templates are handled by the function url_for
> * url_for() -> generates the URLs from the information stored in the application URL map
> * url_for accepts template filename as first argument and list of key value pairs which are required for corresponding view functions
* Where are the images and custom JavaScript files are stored?
> * These files stored in directory "static" under the main application directory