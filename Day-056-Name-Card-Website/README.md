# Day 56 – Name Card Website

## 📖 Overview

This project is part of the 100 Days of Code: The Complete Python Pro Bootcamp by Dr. Angela Yu.

On Day 56, I continued learning the fundamentals of Flask, a lightweight Python web framework used to build web applications.

In this project, I developed a personal Name Card Website using Flask. The application uses Flask's routing functionality to display a webpage when the user visits the homepage.

The project introduces the concept of separating Python backend logic from HTML templates using Flask's `render_template()` function.

Instead of writing the entire HTML content directly inside a Python function, the application stores the webpage separately inside a `templates` folder. Flask automatically locates and renders the `index.html` file when the homepage is accessed.

The application is initialized using `Flask(__name__)`, and the `@app.route('/')` decorator maps the root URL to the `home()` function.

This project demonstrates how Flask connects Python functions with HTML templates to create structured web applications.

## 🎯 Objectives

- Understand the fundamentals of Flask and Python web development.
- Learn how to create and initialize a Flask application.
- Understand the purpose of `Flask(__name__)`.
- Learn how Flask routing works using the `@app.route()` decorator.
- Create a homepage using the root URL `/`.
- Understand how Python functions handle incoming web requests.
- Learn the purpose of Flask's `render_template()` function.
- Understand how Flask searches for HTML templates.
- Learn the importance of the `templates` directory in Flask applications.
- Separate HTML content from Python backend code.
- Understand how Flask connects Python functions with HTML files.
- Learn how to return rendered HTML templates as responses.
- Understand the purpose of `__name__` and `__main__`.
- Learn how to run a Flask application using `app.run()`.
- Understand how debug mode helps during application development.

## 🛠️ Technologies Used

- **Python** – Main programming language used to develop the application.
- **Flask** – Lightweight Python web framework used to create the web application and handle URL routing.
- **HTML** – Used to structure and display the personal name card webpage.
- **CSS** – Used to style the webpage and customize the appearance of the name card.
- **Jinja2** – Flask's default template engine, used to render HTML templates and support dynamic content.
- **Decorators** – Uses Flask's `@app.route()` decorator to associate URLs with Python functions.
- **render_template()** – Flask function used to load and render HTML files stored inside the templates directory.

## 📚 Concepts Practiced

| **Concept**          | **Description**                                                         |
| -------------------- | ----------------------------------------------------------------------- |
| Flask                | A lightweight Python framework used to develop web applications.        |
| `Flask(__name__)`    | Creates a Flask application instance and identifies the current module. |
| `@app.route()`       | Maps a specific URL to a Python function.                               |
| URL Routing          | Directs incoming URL requests to their corresponding Python functions.  |
| Root Route `/`       | Defines the homepage of the web application.                            |
| Functions            | Defines Python functions to handle incoming web requests.               |
| `render_template()`  | Loads and renders HTML templates stored in the templates directory.     |
| HTML Templates       | Separate HTML files used to structure the webpage.                      |
| Templates Directory  | Default directory where Flask searches for HTML template files.         |
| Jinja2               | Template engine used by Flask to render HTML templates.                 |
| Return Statement     | Returns the rendered HTML page as a response to the browser.            |
| `__name__`           | A special Python variable that identifies the current module.           |
| `__main__`           | Checks whether a Python file is being executed directly.                |
| `app.run()`          | Starts the Flask development server.                                    |
| Debug Mode           | Enables debugging features and automatic reloading during development.  |
| Backend and Frontend | Separates Python application logic from the HTML presentation layer.    |

## ⚙️ How It Works

**Import Required Modules:** Imports `Flask` and `render_template` from the Flask package to create the application and render HTML templates.

**Create Flask Application:** Initializes the Flask application using `Flask(__name__)`.

**Create the Homepage Route:** Uses `@app.route('/')` to define the root URL of the application.

**Define the Home Function:** Creates a `home()` function that executes whenever a user accesses the homepage.

**Render the HTML Template:** Uses `render_template('index.html')` to locate and load the `index.html` file from the templates directory.

**Display the Name Card Website:** Flask processes the HTML template and sends the rendered webpage back to the user's browser.

**Run the Flask Application:** Uses `app.run(debug=True)` to start the local development server and make the website accessible through a browser.

## 💻 Key Implementation Details

### 1. Importing Required Modules

```python
from flask import Flask, render_template
```

Imports the required components from the Flask package.

- `Flask` – The class used to create a Flask web application.
- `render_template` – A Flask function used to render HTML templates stored in the templates directory.

The Flask package needs to be installed separately using pip.

### 2. Creating the Flask Application

```python
app = Flask(__name__)
```

Creates an instance of the Flask application.

- `Flask` – The class used to initialize the web application.
- `__name__` – A special Python variable that contains the name of the current module.

Flask uses this information to locate resources associated with the application, such as templates and static files.

The variable `app` represents the Flask application and is used to define routes and run the web server.

### 3. Creating the Homepage Route

```python
@app.route('/')
def home():
```

Defines the homepage of the application.

- `@app.route('/')` – Maps the root URL to the `home()` function.
- `home()` – Python function executed whenever a user visits the homepage.

The `/` represents the root URL of the website.

For example:

```text
http://127.0.0.1:5000/
```

Whenever the user visits this URL, Flask automatically calls the `home()` function.

### 4. Rendering the HTML Template

```python
return render_template('index.html')
```

Uses Flask's `render_template()` function to load and display an HTML file.

- `render_template()` – Loads an HTML template and returns it as a rendered response.
- `'index.html'` – Name of the HTML file that needs to be displayed.

Flask automatically searches for the specified HTML file inside a folder named `templates`.

For example, the application expects the following structure:

```text
Day-056-Name-Card-Website/
│
├── templates/
│   └── index.html
│
└── server.py
```

When `render_template('index.html')` is executed, Flask:

1. Searches for the `templates` directory.
2. Locates the `index.html` file.
3. Processes the HTML template using the Jinja2 template engine.
4. Returns the rendered HTML content to the browser.

**Important:** The `templates` folder must be named exactly `templates` and should be placed in the Flask application's root directory by default.

### 5. Understanding the Templates Directory

The `templates` directory is a special folder recognized by Flask.

It stores the HTML files that are rendered using the `render_template()` function.

In this project, `index.html` contains the structure and content of the Name Card Website.

Keeping HTML files separate from Python code makes the application easier to organize, maintain, and modify.

Instead of writing HTML directly inside Python functions, Flask allows developers to manage webpage content through separate template files.

### 6. Running the Flask Application

```python
if __name__ == "__main__":
    app.run(debug=True)
```

Checks whether the Python file is being executed directly.

- `__name__` – Contains the name of the current Python module.
- `"__main__"` – Indicates that the file is being executed directly rather than imported into another Python file.
- `app.run()` – Starts the Flask development server.
- `debug=True` – Enables debug mode, provides detailed error messages, and automatically reloads the application when code changes are detected.

After executing the Python file, the Flask application becomes accessible through the local development server:

```text
http://127.0.0.1:5000/
```

## 🔄 Application Flow

| **Step** | **Process**                | **Description**                                                      |
| -------- | -------------------------- | -------------------------------------------------------------------- |
| 1        | Application Initialization | Flask application is created using `Flask(__name__)`.                |
| 2        | User Request               | User opens the website's root URL.                                   |
| 3        | URL Routing                | Flask identifies the matching `/` route.                             |
| 4        | Function Execution         | The `home()` function is executed.                                   |
| 5        | Template Rendering         | `render_template()` loads `index.html` from the templates directory. |
| 6        | HTTP Response              | Flask returns the rendered HTML page to the browser.                 |
| 7        | Webpage Display            | Browser displays the Name Card Website.                              |

## 📂 Project Structure

```text
Day-056-Name-Card-Website/
│
├── static/
│   └── css/
│       └── styles.css
│
├── templates/
│   └── index.html
│
├── server.py
└── README.md
```

**server.py** – Contains the Flask application, application initialization, homepage route, template rendering, and server execution logic.

**templates/** – Stores the HTML templates used by the Flask application.

**index.html** – Contains the HTML structure and content of the Name Card Website.

**static/** – Stores static resources such as CSS files, images, and other frontend assets.

**styles.css** – Contains the styling rules used to customize the appearance of the webpage.

**README.md** – Documents the project's functionality, technologies, concepts, and implementation details.

## ▶️ How to Run the Project

**Step 1: Install Flask**

Open the terminal and execute:

```bash
pip install flask
```

**Step 2: Navigate to the Project Folder**

Open the `Day-056-Name-Card-Website` folder in Visual Studio Code.

**Step 3: Verify the Project Structure**

Make sure that the `server.py` file and `templates` folder are present in the project directory.

**Step 4: Run the Python File**

Open the terminal and execute:

```bash
python server.py
```

**Step 5: Open the Application**

Once the Flask development server starts successfully, open your browser and visit:

```text
http://127.0.0.1:5000/
```

**Step 6: View the Website**

The browser will display the Name Card Website rendered from the `index.html` template.

## 🔐 Important Notes

- Flask must be installed before running the application.
- The application runs on Flask's local development server.
- The default Flask port is `5000`.
- The `templates` directory must be placed in the application's root directory unless a custom template folder is configured.
- The HTML file must be named `index.html` to match the filename passed to `render_template()`.
- The `render_template()` function automatically searches for HTML files inside the templates directory.
- Static files such as CSS, JavaScript, and images should be stored inside the `static` directory.
- The root route `/` is used to display the homepage.
- The application uses Flask's default Jinja2 template engine.
- Debug mode should only be enabled during development and not in a production environment.
- The project uses a separate HTML template instead of returning HTML directly from a Python function.

## 🧠 What I Learned

- Understanding the fundamentals of Flask and Python web development.
- Creating and initializing a Flask application using `Flask(__name__)`.
- Understanding how Flask's routing mechanism works.
- Using the `@app.route()` decorator to define application routes.
- Creating a homepage using the root URL `/`.
- Understanding how Python functions handle incoming web requests.
- Learning how to use Flask's `render_template()` function.
- Understanding the purpose of the templates directory.
- Loading and rendering separate HTML files using Flask.
- Understanding how Flask uses the Jinja2 template engine.
- Separating HTML frontend content from Python backend logic.
- Understanding how Flask sends rendered HTML responses to the browser.
- Learning the purpose of `__name__` and `__main__`.
- Running a local Flask application using `app.run()`.
- Understanding the purpose of debug mode during development.
- Learning how Python and HTML work together to build web applications.

## 🚀 Future Improvements

- Add more personal information, including name, profession, skills, and contact details.
- Add social media links such as GitHub, LinkedIn, and Instagram.
- Improve the website's appearance using custom CSS.
- Add profile pictures and other visual elements.
- Make the website responsive for mobile, tablet, and desktop screens.
- Add animations and hover effects to improve the user experience.
- Use Jinja2 variables to display dynamic information.
- Create additional pages such as About Me, Projects, and Contact.
- Add navigation links between different pages.
- Add a downloadable resume or CV section.

## 🔑 Key Takeaway

This project strengthened my understanding of Flask and the fundamentals of Python web development.

By building a Name Card Website, I learned how to create a Flask application, define URL routes, and render separate HTML files using Flask's `render_template()` function.

It also helped me understand the importance of separating backend Python logic from frontend HTML content and how Flask uses templates to generate webpages.

This project was a practical introduction to Flask's template rendering functionality and provided a foundation for building more structured and dynamic Python-based web applications.
