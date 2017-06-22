Instructions on how to setup Kudryavka on your local computer.

## Table of contents

<!-- MarkdownTOC -->

- [Installation](#installation)
- [Configuration](#configuration)
    - [Environment variables](#environment-variables)
    - [Admin account](#admin-account)
- [Database](#database)
- [Running the server](#running-the-server)

<!-- /MarkdownTOC -->


## Installation

First, clone my project locally

    $ git clone git@github.com:TaijaQ/Kudryavka.git

Make sure you have Python installed. I use virtualenvwrapper to create a virtual environment for the project, you can install it with pip:

    $ pip install virtualenvwrapper

Then create a new environment for your project in its directory, using the requirements file in my project to also automatically install the packages.

    $ mkvirtualenv -r requirements.txt kudryavka

If you want to install the required packages by hand, you can also run:

    (env) $ pip install -r requirements.txt

To activate the environment, type:

    $ workon kudryavka

To stop working in the environment, you simply use:

    (env) $ deactivate

## Configuration

We'll need to configure your settings before we can get to work.

### Environment variables

There are a few envirnoment variables used in the production settings. Run:

    (env) $ nano secrets.sh

Then add these lines to it:

    export SECRET_KEY='your_secret_key'
    export ACCESS_TOKEN=''
    export DEBUG=True
    export DATABASE_USER='user'
    export DATABASE_NAME='name'
    export USER_PASSWORD='password'
    export TIME_ZONE='Europe/Helsinki'

Replacing the variables with your own information. Since you don't ever run `django-admin startproject`, which will automatically add a randomly-generated `SECRET_KEY` to a project, you can get one with [MiniWebTool's generator](http://www.miniwebtool.com/django-secret-key-generator/).

After that, you will need to to load the variables into every terminal session with the command:

    (env) $ source secrets.sh

**NOTE!**
Remember to add `secrets.sh` to your `.gitignore` file.

### Admin account

You'll need to create a django superuser. Enter this command and it will ask for your information interactively:

    (env) 4 ./manage.py createsuperuser

## Database

We need to create a Postgres database. If you don't have it, install it.

We can use the command line tool to create the user and database. Run the following command:

    $ psql

If the `$` in your command line prompt has been replaced with `#`, you know you've succeeded. Create a user and the database with the following seperate commands:

    CREATE USER name WITH PASSWORD 'password';
    CREATE DATABASE db_name OWNER name;

Then add the user and database name to the settings file.

You will need to migrate the changes with this command:


    (env) $ ./manage.py createsuperuser


## Running the server

In the project folder, run:

    (env) $ ./manage.py runserver

Now you can visit the URL `http://127.0.0.1:8000/`, where you should see the Kudryavka project.

Up in the corner, there's the `ADMIN` link which will take you straight to the admin page (you can login with the superuser account). I recommend adding some project categories, projects and posts there first so you can see how the data looks on the main site.