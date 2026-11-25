---
title: 'Flask Part 1: Introduction'
description: 'In this series of posts, we will explore Flask, a web microframework for Python. We will start with an introduction to its main features and how to set up a basic environment.'
pubDate: '2025-09-17'
heroImage: '../../../assets/blog/api-flask-1/python.jpg'
heroImageAlt: 'Python code on a computer screen'
tags: ['python', 'web_development']
lang: 'en'
---

Hello again. Today I'm starting a series of posts about Flask, a lightweight web framework for Python. We'll go through its main features, how to set up a basic environment and how to build simple web apps. Later posts will get into more advanced stuff; today is about the basics: what Flask is, why you'd use it and how to get started. If you've used Flask before, you can skip this one or skim it in case something is new.

## What is an API?

Before we get into Flask, we need to be clear about what we're building: an API. An API (Application Programming Interface) is a set of rules and protocols that let two applications talk to each other. In plain terms, it defines how different pieces of software should interact.

Think of a restaurant menu. The menu lists the dishes you can order and tells you what's in them. You pick one, the kitchen (the system) makes it and brings it out. You don't need to know how the food is cooked, only what's available and how to ask for it. An API works the same way: it gives you a list of operations and a description of what they do. Developers don't need to know how the API is implemented inside, just which operations exist and how to call them.

Another idea you need is client-server. The client is the app or device that asks for services or resources; the server is the one that provides them. They talk over a network, usually with standard protocols like HTTP.

The client sends a request, the server processes it and sends back a response. Each side sticks to its job: the client handles the interface and the user experience, the server handles data processing and resources. A web app is the usual example: the browser is the client and the web server is the server.

Okay, Raul, that's nice, but why should I learn what an API is, or why do we need one? Because almost everything you use depends on one. When you open a social media app on your phone, it's talking to a server through an API to read and send data. Same with a messaging app, an online shop or the app where you keep your to-do list. Building and consuming APIs is one of those things you end up needing sooner or later. And as I said, splitting client and server makes an app easier to maintain and to scale.

## Introduction to Flask

### What is Flask?

Flask is a web microframework for Python. It lets you put a web app together without spending half the afternoon fighting the project structure. Armin Ronacher created it and released it in 2010 as part of the Pocoo project. It became popular with developers of all levels because it's simple and flexible, and because it doesn't force you down one path.

A micro-what? Let's start with what a framework is; then a microframework makes sense. A framework is a set of tools, libraries and conventions that gives you a structure and ready-made solutions for problems that keep coming up. That way you can focus on the business logic of your application instead of low-level technical details. That's the formal definition. To picture it, think of a box of LEGO. You get pieces and tools to build different structures. A framework does the same: it gives you reusable components so you can build more efficiently. Django, another Python framework, comes with built-in tools for databases, user authentication and URL routing, which helps when the app is complex. As my grandfather would say, if it's already done, why reinvent the wheel? That's the philosophy behind frameworks.

With that clear, a microframework is a web framework that gives you a minimal structure and a basic set of tools. Full frameworks include a wide range of built-in features; microframeworks stick to the essentials and leave the architecture and dependencies to you. Flask is the classic example. I'd add that it's a good fit for small and medium projects, quick prototypes and apps that need a lot of customization. With Flask you get the bare minimum and then add the libraries you need. Maximum flexibility, as I said.

### Why Flask for beginners?

If you're somewhat familiar with the programming world, you know Python has plenty of web frameworks. The best known are Flask, Django and FastAPI. Each has its pros and cons, but Flask is a great starting point for a few reasons:

1. It's simple. The learning curve is gentle and the syntax is easy to read, so you understand how it works and have something running in no time.

2. The official documentation is extensive and well organized. Finding what you need doesn't turn into a treasure hunt.

3. You choose the tools and libraries. If something doesn't fit, you swap it out.

4. There's an active community behind it, with tutorials, extensions and people answering questions. That matters when you're starting.

I don't use Django because it's too complex for beginners: the learning curve is steeper and it comes with so many built-in features that it can be overwhelming.

FastAPI is great for building fast, efficient APIs, but it can be a bit advanced for beginners because of the focus on static typing and asynchronous features. Flask sits in a nice middle ground between simple and functional, so it's accessible without being limited. That's why I picked it for this first post in the series. The basic concepts here will also carry over to any other framework or language, like Node.js, Ruby on Rails, etc.

### Installation and Setup

Getting started with Flask is easy. First, check that you have Python installed:

```bash
python3 --version
```

Note: on some systems, especially Windows, you might need to use `python` instead of `python3`. I'd still recommend `python3` whenever you can, because plain `python` often points to Python 2, which is obsolete.

If for some reason you don't have Python, you can download it:

- **Windows**: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
- **macOS**: [https://www.python.org/downloads/macos/](https://www.python.org/downloads/macos/)
- **Linux**: use your distribution's package manager. On Ubuntu, for example: `sudo apt-get install python3`

Once Python is installed, the next step is to check that you have `pip`, Python's package manager. It usually comes installed by default, but you can check with:

```bash
pip3 --version
```

If you don't have it installed, you can follow the instructions here: [https://pip.pypa.io/en/stable/installation/](https://pip.pypa.io/en/stable/installation/)

But as I said, you probably have it.

Now let's create a virtual environment for the project. This is the usual practice to isolate dependencies and avoid conflicts with other Python installations on your system. If you work on several projects that need different versions of a package, this saves you from a mess. Go to the folder where you want to create your project and run:

```bash
python3 -m venv venv
```

The first `venv` is the command to create a virtual environment, and the second is the name of the folder where the environment will be stored. You can change it if you want, but `venv` is the common name.

And to activate the virtual environment:

- **Windows**:

```bash
venv\Scripts\activate
```

- **macOS/Linux**:

```bash
source venv/bin/activate
```

Once the environment is created and activated, the next step is to install Flask:

```bash
pip install Flask
```

And that's it. To check that Flask installed correctly, run:

```bash
python3 -m flask --version
```

If everything went well, you should see the version of Flask you installed.

Now create the `requirements.txt` file. It's the convention in Python projects for listing dependencies, so another machine can install everything with a single command:

```bash
pip freeze > requirements.txt
```

Also create a `.gitignore` so you don't upload your virtual environment to a Git repository. In the project root, a `.gitignore` with this line:

```bash
venv/
```

And finally, create an `app.py`, which will be the main file of the application, in the project root:

```bash
touch app.py
```

Open it in your favorite code editor and add this to `app.py`:

```python
# Import the Flask class from the flask module
# This is the main class we'll use to create our web application
from flask import Flask

# Create an instance of the Flask application
# __name__ tells Flask the name of the current module
# Flask uses this to know where to look for files like templates and static files
app = Flask(__name__)

# Define a route using the @app.route() decorator
# '/' means this function will run when someone visits the root of our site
# For example: http://localhost:5000/
# A decorator in Python is a way to modify a function's behavior
# For example, @app.route('/') tells Flask that this function handles requests to the '/' route
@app.route('/')
def hello():
    """
    This function is called a 'view function'
    It runs every time someone makes a GET request to '/'
    What this function returns is what the user will see in their browser
    """
    return "Hello, world!"

# This condition checks if we are running this file directly
# (not importing it from another file)
if __name__ == '__main__':
    # Start the Flask development server
    # debug=True means:
    # - If there are errors, they will be shown in the browser
    # - If you change the code, the server will automatically restart
    # - NEVER use debug=True in production for security reasons
    app.run(debug=True)
```

## 3. HTTP Fundamentals

### HTTP Methods (GET, POST, PUT, DELETE)

HTTP methods are a set of verbs that say what action you want to take on a resource. The most common ones are:

- **GET**: used to request data from a resource. It's the most common method and it retrieves information without modifying it. When you visit a webpage, your browser sends a GET request to the server to get the content.

- **POST**: used to send data to a server to create or update a resource. Unlike GET, POST can change the server's state. When you submit a form on a webpage, the data usually goes in a POST request.

- **PUT**: used to update an existing resource, or to create one if it doesn't exist. Unlike POST, which can create multiple resources, PUT is idempotent: sending the same request once or several times has the same effect. If you're updating a user's information in a database, you'd use a PUT request.

- **DELETE**: used to delete a specific resource. Like PUT, DELETE is idempotent. If you want to delete a blog post, you send a DELETE request to the server.

### Basic Status Codes (200, 201, 404, 500)

HTTP status codes are standard responses that web servers send to clients (browsers or applications) to say how a request went. Some of the most common ones:

- **200 OK**: the request was processed successfully and the server returned the requested information. It's the most common code and it's used for successful GET requests.

- **201 Created**: the request was processed successfully and a new resource was created. It's commonly used in responses to POST requests that create something on the server.

- **404 Not Found**: the server couldn't find the requested resource. This can happen if the URL is wrong or if the resource was deleted. It's one of the best-known codes and it shows up when a webpage doesn't exist.

- **500 Internal Server Error**: the server hit an unexpected error and couldn't complete the request. It's a sign that something went wrong on the server, but it doesn't tell you what.

Broadly, HTTP status codes fall into five main categories:

Although 1xx codes exist, we won't use them for a basic API like the one we're building.

- **2xx: Success**, either because the request was processed correctly or because a resource was created.
- **3xx: Redirection**, for example 301 Moved Permanently or 302 Found. These are more common on web pages than in APIs.
- **4xx: Client Error**, for example 400 Bad Request, 401 Unauthorized, 403 Forbidden and 404 Not Found.
- **5xx: Server Error**, for example 500 Internal Server Error, 502 Bad Gateway and 503 Service Unavailable.

### Headers and Body

Headers and the body are two main components of an HTTP request or response, and together they let clients and servers understand each other.

**Headers**: metadata that gives extra information about the request or response. They sit at the top and are name-value pairs. They carry things like the content type (Content-Type), the content length (Content-Length), cookies or authentication. A common request header is "User-Agent", which says which browser or client is asking.

**Body**: the part that carries the actual data. In a request it can hold forms, files or JSON, depending on the HTTP method (POST or PUT, for example). In a response it usually holds the requested content: HTML, JSON, images, etc. It's optional in some requests (like GET) but required in others (like POST).

## 4. JSON as a Data Format

### What is JSON?

JSON (JavaScript Object Notation) is a lightweight text format for exchanging data. It's easy for people to read and write, and easy for machines to parse and generate. Its syntax is a subset of JavaScript, but it's language-independent, so you can use it in almost any programming language.

### Advantages of JSON

1. It reads well. If it's properly formatted and structured, anyone can follow the structure, which helps when you work in a team and when you debug problems.

2. It's light. The structure is simple and uses fewer characters than formats like XML, so there are fewer bytes to send and the application runs faster.

3. It's compatible with almost every modern programming language, which makes it easy to use in different environments and platforms.

4. It handles complex data structures, like nested objects and arrays. That covers a lot of applications.

JSON isn't the only option for exchanging data, but it's the most popular one in modern web development. There's also XML, YAML and CSV, and JSON still ended up as the de facto standard because of the advantages I just mentioned.

### Basic Structure

JSON is built on name-value pairs and supports several data types: objects, arrays, strings, numbers, booleans and nulls. A basic example:

```json
{
  "name": "John",
  "age": 30,
  "isStudent": false,
  "address": {
    "street": "123 Fake St",
    "city": "Springfield"
  },
  "phoneNumbers": ["123-456-7890", "987-654-3210"]
}
```

Compared to XML, another common data format, JSON is usually more compact and easier to read. The same dataset in XML:

```xml
<person>
  <name>John</name>
  <age>30</age>
  <isStudent>false</isStudent>
  <address>
    <street>123 Fake St</street>
    <city>Springfield</city>
  </address>
  <phoneNumbers>
    <phoneNumber>123-456-7890</phoneNumber>
    <phoneNumber>987-654-3210</phoneNumber>
  </phoneNumbers>
</person>
```

As you can see, JSON is more concise and easier to read. That's why it's used so much for data interchange in modern web applications.

## 5. Routes and Decorators

### @app.route()

If you've been following the post, you've already seen an example of how to define a route in Flask with the `@app.route()` decorator. That decorator links a specific URL to a function in your application. When someone visits that URL, the function runs and returns a response. For example, in the code from earlier:

```python
@app.route('/')
def hello():
    return "Hello, world!"
```

Here `@app.route('/')` says that `hello()` runs when someone visits the root of the site (http://localhost:5000/). The function returns the text "Hello, world!", which is what the user sees in the browser.

### HTTP Methods in Routes

We've already seen the HTTP methods (GET, POST, PUT, DELETE). In Flask you can say which methods a route accepts with the `methods` parameter of the `@app.route()` decorator. By default, a route only accepts GET. Here's an example of a route that takes both GET and POST:

```python
from flask import request

@app.route('/tasks', methods=['GET', 'POST'])
def handle_tasks():
    if request.method == 'GET':
        return "List all tasks"
    elif request.method == 'POST':
        return "Create a new task"
```

The `/tasks` route accepts both. Inside `handle_tasks()` we check `request.method` and respond accordingly. In the example, GET returns one text and POST returns another.

Personally, I don't like putting several methods in one function. I prefer one function per method, but that's a matter of taste and of what the project needs.

### URL Parameters

So far we've seen basic routes, but you'll often want routes with dynamic parameters. If you're building a task API, you'll want to get, update or delete a specific task by its ID. In Flask you define those with the `<type:name>` syntax. Here's an example:

```python
@app.route('/tasks/<int:id>', methods=['DELETE'])
def delete_task(id):
    return f"Delete task with ID {id}"
```

The `<int:id>` parameter means we expect an integer in the URL, and that value arrives at `delete_task()` as the `id` argument. If someone visits the URL `/tasks/5`, the function runs with `id` equal to 5.

Obviously we'd need to check that the task with that ID exists before deleting it, but that's for future posts. At the end of the post you have the full code for today's API. Do you dare to add checks and improvements?

## 7. Complete CRUD with In-Memory Data

### GET - List all tasks

For now we'll keep tasks in a list in memory. In a real project you'd probably use a database, but to keep things simple and focus on Flask, a list is enough.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)
tasks = []

@app.route('/tasks', methods=['GET'])
def list_tasks():
    return jsonify(tasks)
```

Notice `jsonify`: it turns the task list into JSON so we can send it as a response. That's for the reasons I mentioned earlier about JSON. On top of that, `jsonify` sets the `Content-Type` header to `application/json`, so the client knows the response is JSON.

### POST - Create a new task

```python
@app.route('/tasks', methods=['POST'])
def create_task():
    new_task = request.json
    new_task['id'] = len(tasks) + 1  # Assign ID automatically
    tasks.append(new_task)
    return jsonify(new_task), 201
```

Here `request.json` gives us the data sent in the body of the POST request. We add the new task to the list and return the created task with a 201 (Created) status code. We should check that the data is valid, but we'll cover that in future posts.

### GET by ID - Get a task

```python
@app.route('/tasks/<int:id>', methods=['GET'])
def get_task(id):
    for task in tasks:
        if task['id'] == id:
            return jsonify(task)
    return jsonify({"error": "Task not found"}), 404
```

We look for the task by its ID in the list and return it if we find it. If not, we return a 404 (Not Found) error.

### PUT - Update a task

```python
@app.route('/tasks/<int:id>', methods=['PUT'])
def update_task(id):
    updated_data = request.json
    for task in tasks:
        if task['id'] == id:
            task.update(updated_data)
            return jsonify(task)
    return jsonify({"error": "Task not found"}), 404
```

### DELETE - Delete a task

```python
@app.route('/tasks/<int:id>', methods=['DELETE'])
def delete_task(id):
    for task in tasks:
        if task['id'] == id:
            tasks.remove(task)
            return jsonify({"message": "Task deleted"})
    return jsonify({"error": "Task not found"}), 404
```

## 8. Testing with Postman

### Configure Requests

Postman is one of the handiest tools for testing an API. It lets you create, share, test and document APIs. You send HTTP requests and see the responses, which makes debugging and development easier.

You can also use other tools, like curl or requests in Python. With curl:

```bash
curl -X GET http://localhost:5000/tasks
```

Or with requests in Python:

```python
import requests
response = requests.get('http://localhost:5000/tasks')
print(response.json())
```

### Test Each Endpoint

To test the endpoints we've created, open Postman and create a request for each of the HTTP methods we've implemented (GET, POST, PUT, DELETE). Get the URL right (for example, `http://localhost:5000/tasks` to list all tasks) and pick the correct HTTP method.

The GitHub repository I link at the end of the post has everything we've done plus some extras so you can try it directly. Tests included.

### Verify Responses

For each request you send, Postman shows you the server's response: the status code, the headers and the body. Check that it's what you expect. For example, when you create a task with a POST request, you should get a 201 status code and the created task in the response body.

![Postman Example](/api-flask-1/postman.png)

## 9. Basic REST Concepts

### What is REST?

REST (Representational State Transfer) is an architectural style for designing web services, based on a set of principles and constraints. Roy Fielding introduced it in his doctoral dissertation in 2000. It's widely used to build APIs that let clients and servers communicate over HTTP.

The API we've built today is RESTful because it follows the principles of REST. These principles are:

1. **Client-Server**: there's a clear separation between client and server. The client handles the user interface and the user experience, and the server handles data processing and resource management.

2. **Stateless**: each request from the client has to contain all the information needed to understand and process it. The server doesn't store any client state between requests, so each request is independent and doesn't depend on previous ones.

3. **Cacheable**: server responses have to be labeled as cacheable or non-cacheable. If a response can be cached, the client stores it and reuses it for future requests, which improves performance and reduces the load on the server.

4. **Uniform Interface**: REST defines a uniform interface between client and server, which simplifies the architecture and improves interoperability. That includes resources identified by URLs, standard HTTP methods (GET, POST, PUT, DELETE) and representing resources in standard formats like JSON or XML.

5. **Layered System**: the REST architecture can be made up of multiple layers, and each layer has a specific function. That gives scalability and flexibility to the system design.

APIs can be divided by what they return (JSON, XML, HTML) and by how they're designed (REST, SOAP, GraphQL). Today we've seen a REST API that returns JSON.

There are other API design styles too, like SOAP (Simple Object Access Protocol) and GraphQL. SOAP is an XML-based protocol that defines a set of rules for communication between applications, while GraphQL is a query language for APIs that lets clients request exactly the data they need.

Our API is RESTful because it follows the principles of REST and uses HTTP as its communication protocol. It also returns data in JSON, a lightweight and easy-to-use format for data interchange.

### Resources and URIs

In a REST API, resources are the entities exposed through the API. Each resource needs a unique URI (Uniform Resource Identifier) that identifies it. In our task API, for example, we could have these URIs:

- `/tasks`: to access the collection of tasks.
- `/tasks/{id}`: to access a specific task by its ID.

When defining resource URIs, it helps to follow a few naming rules. Some recommendations:

- Use plural nouns for resource names (for example, `/tasks` instead of `/task`).
- Use hyphens to separate words in URIs (for example, `/completed-tasks` instead of `/completedtasks`).
- Avoid verbs in URIs, because the HTTP method (GET, POST, PUT, DELETE) already says what you want to do with the resource.

And that's all for today. In the next post in the series I'll get into more advanced topics: data validation, error handling and authentication. If you have any questions or suggestions, leave a comment. See you next time!

By the way, before I forget: here's the link to the GitHub repository with all the code from today plus some extras so you can try it directly. Tests included.

[GitHub Repository](https://github.com/RaulCasado/flask-blog-init)