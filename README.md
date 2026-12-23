# Assessment: Flask Microblog 
This assessment introduces Flask through the [Flask Mega Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world) series.

## Author
- Kash Farhadi

### Reference Material and Credits
- Miguel Grinberg -- Flask Mega Tutorial Author

### Part 1: Hello World
- Learn how to set up a Flask project.
- Run a simple Flask web application.

### Part 2: Templates
- Generate a more elaborate web page that has a complex structure and many dynamic components.
- Create template html pages so you DRY and separates the user interface layout from the business logic. 


### Part 3: Web Forms
- Create forms to allow users to submit blog posts and  log in to the application.
- Implement the FlaskWTF extension

### Part 4: Database

- Implement SQLAlchemy that allows development with a simple SQLite database without a server. Then at the time of deployment, choose a more robust server to a production server without altering your application.
- Implement Alembic, for a robust way to make changes to your database in the future.

## Getting Started

### Run it
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
export SECRET_KEY_FOR_RUN="$(openssl rand -hex 32)"
pipenv run python -c 'import os; from microblog import flask_app; flask_app.config["SECRET_KEY"] = os.environ["SECRET_KEY_FOR_RUN"]; flask_app.run(host="127.0.0.1", port=5000)'
```

Then open http://127.0.0.1:5000/.

The app sets no `SECRET_KEY`, so the plain `pipenv run flask --app microblog run` serves the home page but returns an error on `/login`. The command above sets a temporary key for that run.

`flask_app.db` is committed and already at the latest migration. `pipenv run flask --app microblog db upgrade` is only needed for a new database. The posts on the home page are hard-coded sample data, and signing in only shows a message.

## Built With:

- [Python](https://wiki.python.org/moin/BeginnersGuide) --  an object-oriented, high-level programming language that uses simple, easy to learn syntax emphasizes readability and therefore reduces the cost of program maintenance.

- [Flask](https://palletsprojects.com/p/flask/) -- a lightweight WSGI web application framework that is designed to make getting started quick and easy.

- [FlaskWTF](https://flask-wtf.readthedocs.io/en/stable/)--a flask extension that simplifies integration of Flask and WTForms.

- [FlaskSQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/) -- an extension for Flask that adds support for SQLAlchemy to your application. It provides useful defaults and helpers that make it easier to accomplish common tasks.

- [Alembic](https://bitbucket.org/zzzeek/alembic/src/master/)--a database migrations tool for SQLAlchemy.

