### Vorbereitung
    sudo apt-get install python-pip
    sudo pip install virtualenv virtualenvwrapper

### Virtualenv
    virtualenv arsenius
    cd arsenius
    source bin/activate

### Django
    pip install Django
    django-admin.py startproject gittisbox
    cd gittisbox

### Install uWSGI in das virtualenv
    pip install uwsgi
    _(python2.7-dev muss installiert sein, war es aber schon)_


