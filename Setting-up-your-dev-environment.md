#### Install python-setuptools

`sudo apt-get install python-setuptools`

#### Install and initialize a virtual python environment

`sudo pip install virtualenv` || `sudo apt-get install python-virtualenv`

`sudo pip install virtualenvwrapper` || `sudo apt-get install virtualenvwrapper`

#### Add the following to your bashrc/zshrc file
`export WORKON_HOME=~/.environments`

`source /usr/local/bin/virtualenvwrapper.sh`

`source ~/.zshrc` || `source ~/.bashrc`

`mkvirtualenv onlineweb4`


#### Clone the Onlineweb4 repo at a location of your choosing
`git clone git@github.com:dotKom/onlineweb4.git`

`cd onlineweb4`

`pip install -r requirements.txt`

Run tests

`nosetests tests/`