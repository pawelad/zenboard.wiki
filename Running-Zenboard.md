Zenboard is [12 Factor][12 factor] compliant, and uses environment variables to manage configuration variables. To run it yourself, you need at least `SECRET_KEY` set (either explicitly or in `.env` file), a database (settings default to local PostgresSQL but that can be overridden with `DATABASE_URL`) and a Redis instance (`REDIS_CACHE_URL`).

It's Heroku / dokku / Foreman / Honcho / Procfile compatible, leverages `gunicorn` and `whitenoise`, and can be run with one simple command of your choice:

```shell
$ export SECRET_KEY='...'
$ pip3 install -r requirements.txt
$ python src/manage.py migrate
$ # One of:
$ python src/manage.py runserver
$ ...
$ heroku local web
$ ...
$ foreman start
$ ...
$ honcho start
$ ...
```

## Configuration
Zenboard uses `python-decouple` and `dj-database-url` to manage configuration variables. You can have a look at the settings file to see what values are configurable, but for reference here's what I use locally:

```shell
$ cat .env
SECRET_KEY='...'
DEBUG=True
DATABASE_URL='postgres://localhost/zenboard'
REDIS_CACHE_URL='redis://127.0.0.1:6379/0'
GITHUB_API_TOKEN='...'
ZENHUB_API_TOKEN='...'
```


[12 factor]: https://12factor.net/
