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
    (python2.7-dev muss installiert sein, war es aber schon)

### Test von uWSGI und Python
    vim test.py
    `# test.py`
    `def application(env, start_response):`
    start_response('200 OK', [('Content-Type','text/html')])
    return ["Hello World"]`


