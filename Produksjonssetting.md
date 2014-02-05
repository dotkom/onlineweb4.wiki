* Lag release på github. Sjekk versjonsnummer og skriv semidetaljert hva releasen dreier seg om. Se på andre releases for inspirasjon.

* ssh root@morgan.online.ntnu.no #Logg inn
* cd /var/websites/onlineweb4
* source /usr/local/pythonenv/onlineweb4/bin/activate
* find . -name '*.pyc' -delete
* git fetch --tags
* git checkout "tag navn, altså versjon"
* pip install -r requirements.txt
* python manage.py syncdb
* python manage.py migrate --delete-ghost-migrations
* python manage.py collectstatic --no-input
* supervisorctl restart onlineweb4
* supervisorctl restart mommy
* service nginx restart

