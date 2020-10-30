## poetry
Poetry is a Python utility that manages Python dependencies by installing them into a virtual environment. It provides a functionality to run commands with the dependencies available to the command.

The basics:

```bash
poetry install
poetry run python manage.py runserver
```

## email
[Postmark](https://postmarkapp.com/) is used to send email. Transactional emails allow the app to send data for an email to postmark, which fills the data into a template and facilitates the delivery to the recipients.

## testing
No unit tests exist (yet). Instead, all testing is done using manual testing and [Datadog Synthetics](https://docs.datadoghq.com/synthetics/) on both the prod and staging apps.

## releasing
