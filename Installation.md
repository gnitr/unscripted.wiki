## Note

The world visualisation and web api is currently broken as I have moved the server from http to a websocket. It will be repaired soon.

## Requirements

* Python 3.6+

## Set up a development environment

* clone the repo
* checkout the latest stable tag (e.g. 0.3)
* create a virtual environment
* populate it with pip install -r requirements.txt
* create a file called local.py under unscripted/settings with something like this:

`from .base import *`

`DEBUG = True`

`SECRET_KEY = 'yoursecrekey'`

`ALLOWED_HOSTS = ['*']`

`DB_THINGS['PORT'] = 27017`

`UNSCRIPTED_ENGINE_BACKEND = 'pymemdb'`

`UNSCRIPTED_REMOTE_API = 'ws://127.0.0.1:8000/'`

`UNSCRIPTED_REQUEST_BACKEND = 'WSSession'`

`UNSCRIPTED_REQUEST_ASYNC = 1`


* python manage.py migrate
* run the web server: python manage.py ucore runserver
* let it run, now open a different terminal session session and:
* (re)create a new virtual world: python manage.py ucore crunch; python manage.py ucore new
* populate the world with bots: python manage.py utest any repop_well
* simulate 10 cycles: python manage.py utest any simulate --cycle 10

