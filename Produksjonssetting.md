* Lag release på github. Sjekk versjonsnummer og skriv semidetaljert hva releasen dreier seg om. Se på andre releases for inspirasjon.

* ssh root@nansen.online.ntnu.no #Logg inn
* cd /srv/www/onlineweb4/onlineweb4
* source /srv/www/onlineweb4/env/bin/activate
* find . -name '*.pyc' -delete
* git fetch --tags
* git checkout "tag navn, altså versjon"
* pip install -r requirements.txt
* python manage.py syncdb
* python manage.py migrate --delete-ghost-migrations
* python manage.py collectstatic --noinput
* supervisorctl restart onlineweb4
* supervisorctl restart mommy
* service memcached restart
* service nginx restart

Om det er endret watson-parametere, eller watson trenger indeksering (not likely)
* python manage.py buildwatson
