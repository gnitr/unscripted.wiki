## Requirements

* Python 2.7+
* Mongodb 2.6+ or 3.2+

## Set up a development environment

* clone the repo
* checkout the latest stable tag (e.g. 0.2)
* create a virtual environment
* populate it with pip install -r requirements.txt
* start your mongo server (on default port 27017)
* create a file called local.py under unscripted/settings with something like this:

`from .base import *`

`DEBUG = True`

`SECRET_KEY = 'yoursecrekey'`

`ALLOWED_HOSTS = ['*']`

`DB_THINGS['PORT'] = 27017`

* python manage.py migrate
* run the web server: python manage.py runserver 8000
* create a new virtual world with your browser: http://localhost:8000/api/1/worlds?method=POST
* copy the id of the newly created world from the json response (MYWORLDID)
* populate the world with bots: python manage.py utest MYWORLDID repop_well
* visualise the word in your browser: http://localhost:8000/vis/worlds/MYWORLDID/
* run a simulation: python manage.py utest MYWORLDID simulate
* visualise the word in your browser: http://localhost:8000/vis/worlds/MYWORLDID/

