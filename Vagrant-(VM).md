#### Preparations
If you are running Windows, or any other OS where `git config --global core.autocrlf true` seems like a good idea - revert it to `git config --global core.autocrlf false` right now. If you are using a decent editor, it can handle UNIX line breaks just fine. If not, get a decent editor.

Having this set to true can potentially cause you to commit the entire project with access modifiers 777, and we don't want that.

#### Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
Depending on your OS, you may need to put VirtualBox's binary files on your environment path.

#### Install [Vagrant](http://downloads.vagrantup.com/)

`git clone git@github.com:dotKom/onlineweb4.git`

Place yourself in the folder containing the git project, and type
`vagrant up`

The virtual machine will then proceed installing all packages required by OnlineWeb4.

#### Setting up your virtual environment

Place yourself in the folder containing the git project, and type
`vagrant ssh`. If you want you can also ssh to the machine with your regular way of ssh-ing.
Username and password are both `vagrant`

`mkvirtualenv onlineweb4`

#### Installing required python packages for OnlineWeb4

The virtual machine is configured to allow sharing of folders between the guest and host OS. This folder is located at `/vagrant`

`cd /vagrant`

`pip install -r requirements.txt`


