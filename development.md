## email
[Postmark](https://postmarkapp.com/) is used to send email. Transactional emails allow the app to send data for an email to postmark, which fills the data into a template and facilitates the delivery to the recipients.

## testing
No unit tests exist (yet). Instead, all testing is done using manual testing and [Datadog Synthetics](https://docs.datadoghq.com/synthetics/) on both the prod and staging apps.

## delete all connections to database

```sql
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'crossroads';
```

## database configuration

Django requires certain configurations else it will make queries each time to set it.

```sql
ALTER ROLE postgres SET client_encoding TO 'utf8';
ALTER ROLE postgres SET default_transaction_isolation TO 'read committed';
ALTER ROLE postgres SET timezone TO 'UTC';
```

## clear database

```shell
$ python manage.py reset_db
```


## migrating databases

- dump the data to json `python manage.py dumpdata --natural-foreign > dump.json`
- change out the database backend
- `python manage.py migrate`

if this fails then in `python manage.py shell_plus` run:
```python
Page.objects.all().delete()
from django.contrib.contenttypes.models import ContentType
ContentType.objects.all().delete()
```
- `python manage.py loaddata dump.json`

## releasing


## common errors


### postgres database not found

```
...
  File "/usr/local/lib/python3.9/site-packages/django/db/backends/postgresql/base.py", line 187, in get_new_connection
    connection = Database.connect(**conn_params)
  File "/usr/local/lib/python3.9/site-packages/psycopg2/__init__.py", line 127, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
django.db.utils.OperationalError: FATAL:  database "crossroads" does not exist
```

- https://github.com/docker-library/postgres/issues/203

#### Solution

`rm` the container and rebuild from the image

- delete any old database files `rm -rf pg_data`
- `docker ps -a`
- `docker rm <image>`




