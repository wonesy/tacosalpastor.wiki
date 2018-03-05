# Development Setup Guide

This will walk you through how to setup your environment in order to contribute

## Git Repo

Clone the git repo

`git clone git@github.com:wonesy/tacosalpastor.git`

If you don't have access, request to be a collaborator

## Environment Setup

### Linux and MacOSX

After cloning the repo, there is a bash script that installs all necessary packages. Some of the MySQL installation process doesn’t work too well on macs. If you run into errors, open this file and run steps manually

Download the "**secrets.env**" file from the google drive. Place it in the same directory as the below script:

`./install-dependencies.bash`

### Windows

* Install python3.6 [[link](https://www.python.org/downloads/)]
* Install mysql [[link](https://dev.mysql.com/downloads/installer/)]
* Install virtualenv, django, mysqlclient


```bash
pip install virtualenvwrapper-win
mkvirtualenv alpastor
workon alpastor
pip install django
pip install mysqlclient
```

* Install PyCharm [[link](https://www.jetbrains.com/pycharm/download/#section=windows)]

I think when you load the project (assuming you’ve already cloned it via git), the settings that will come along with it via the .idea directory. I assume this works on windows, but I haven’t tried it. If not, there is additional setup required