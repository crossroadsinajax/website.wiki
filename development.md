## email
[Postmark](https://postmarkapp.com/) is used to send email. Transactional emails allow the app to send data for an email to postmark, which fills the data into a template and facilitates the delivery to the recipients.

## testing
No unit tests exist (yet). Instead, all testing is done using manual testing and [Datadog Synthetics](https://docs.datadoghq.com/synthetics/) on both the prod and staging apps.


## migrating databases

- dump the data to json `python manage.py dumpdata > dump.json`
- change out the database backend
- `python manage.py makemigrations`
- `python manage.py migrate`
- `python manage.py loaddata dump.json`

## releasing
