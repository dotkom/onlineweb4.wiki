Av diverse grunner trenger vi disse pakkene:


* imagemagick

    `Brukes i Offline, for å konvertere første side av pdf'en til png.`

    `Tested with version == 8:6.7.7.10.`
* python-ldap

    `Kreves for integrasjon mot ldap`

    `From package repository. Tested on Ubuntu 12.04 precise with version == 2.3.13-1build1`

* libjpeg-dev
* libpng-dev
* libpq-dev
`Kreves i prod for postgresql og må være med i Vagrant også

* Nodejs og NPM til lessc

`sudo apt-get install git-core curl build-essential openssl libssl-dev`

`git clone https://github.com/joyent/node.git`

`git checkout v0.9.9`

`./configure --openssl-libpath=/usr/lib/ssl`

`make`

`make test`

`sudo make install`

`node -v # sjekk at node er installert`

`npm -v # sjekk at npm er installert`

`sudo npm install -g less`
