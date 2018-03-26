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
    # test.py
    def application(env, start_response):
    start_response('200 OK', [('Content-Type','text/html')])
    return ["Hallo Arsenius"]

    uwsgi --http :8000 --wsgi-file test.py
    Port 8000 im Browser ergibt Ausgabe wenn dieser Teil funktioniert

### Test Django
    python manage.py runserver 0.0.0.0:8000 #beachte ggf. ALLOWED_HOSTS in settings.py
    
    wenn das funktioniert, teste web client <-> uWSGI <-> Django:

    uwsgi --http :8000 --module gittisbox.wsgi

### Einrichtung nginx
    gittisbox_nginx.conf im /etc/nginx/sites-available/ Verzeichnis

    # mysite_nginx.conf

    # the upstream component nginx needs to connect to
    upstream django {
        # server unix:///path/to/your/mysite/mysite.sock; # for a file socket
        server 127.0.0.1:8001; # for a web port socket (we'll use this first)
    }

    # configuration of the server
    server {
        # the port your site will be served on
        listen      8000;
        # the domain name it will serve for
        server_name example.com; # substitute your machine's IP address or FQDN
        charset     utf-8;

        # max upload size
        client_max_body_size 75M;   # adjust to taste

        # Django media
        location /media  {
            alias /path/to/your/mysite/media;  # your Django project's media files - amend as required
        }

        location /static {
            alias /path/to/your/mysite/static; # your Django project's static files - amend as required
        }

        # Finally, send all non-media requests to the Django server.
        location / {
            uwsgi_pass  django;
            include     /path/to/your/mysite/uwsgi_params; # the uwsgi_params file you installed
        }
    }

    
