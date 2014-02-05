* Lag release på github. Sjekk versjonsnummer og skriv semidetaljert hva releasen dreier seg om. Se på andre releases for inspirasjon.

* ssh root@morgan.online.ntnu.no #Logg inn
* cd /var/websites/onlineweb4
* source /usr/local/pythonenv/onlineweb4/bin/activate
* find . -name '*.pyc' -delete
* git fetch --tags
* git checkout "tag navn, altså versjon"
* pip install -r requirements.txt
* python manage.py syncdb --migrate
* python manage.py collectstatic #Svar Yes når den spør, dette overskriver statiske filer som har endret seg
* supervisorctl restart onlineweb4
* supervisorctl restart mommy
* service nginx restart

