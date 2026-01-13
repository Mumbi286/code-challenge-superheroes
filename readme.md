# Project Title
Superheroes

# Project Description
This project is a Flask API for a Late Show management system. It allows users to retrieve information about episodes, retrieve information about guests and trach guest appearances on episodes with ratings

# How to Install and Run the project
    - pipenv install 
    - pipenv shell
Installing flask dependencies
    -pip install flask 
Installing Flask-SQLAlchemy and the models for database
    -pip install flask_sqlalchemy
Installing Flask-Migrations
    -pip install flask_migrate
Installing Flask-Restful
    -pip install flask_restful
Installing Flask-mail
    -pip install flask_mail
Installing all dependencies
    - pip install -r requirements.txt

# Running db
    flask init
    flask db migrate -m "Message"
    flask db upgrade head

# Seed the database
    python -m server.seed

# Start the server
    flask run 

# License 
This project is licensed under the MIT license.