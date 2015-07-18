# Linux Server Installation Guide:
###  Install `python` and `nginx`

### Install `virtualenv`
* `pip install virtualenv`

### Create new virtualenv environment
* `virtualenv tartan`
* `cd tartan`
* `./scripts/activate`

### Install Tartan Django package
* `pip install path/to/django-tartan.tar.gz`
* `pip install uwsgi`

## Django Configuration
### Create Django project
`django-admin startproject mysite`

### settings.py
* Add Tartan to the List of `INSTALLED_APPS`: 
```
...
'Tartan',
...
```
* Define `STATIC_URL` and `STATIC_ROOT` for your static files:
```
STATIC_ROOT = '/var/www/static'
```
* Define path where images will be saved:
```
MEDIA_ROOT = '/var/www/media'
MEDIA_URL='/media/'
```

### urls.py
* Add tartan to `urlpatterns`
```
url(r'^tartan/', include ('Tartan.urls')),
```
* Import static url library at the top of the file
```
￼from django.conf.urls.static import static
from django.conf import settings
```
* Define url for static files
```
urlpatterns = [
...
] + static(
    settings.MEDIA_URL, document_root=settings.MEDIA_ROOT) + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```
### Migration
* Create database: `python manage.py migrate`

### Superuser
* `python manage.py createsuperuser`

### Debug Server
* python manage.py runserver 8000`

### Collect static files
* `python manage.py collectstatic`

## uWSGI and nginx
### Start uWSGI
* `uwsgi --socket :8001 --module mysite.wsgi`
* Download uWSGI parameter file and copy it to the main directory of your django app:
https://github.com/nginx/nginx/blob/master/conf/uwsgi_params

### nginx.conf
* includes if not already added:
```
include /etc/nginx/sites-enabled/*;
```
* Create new configuration file in `/etc/nginx/sites-enabled` for your Django-App:
```
upstream django {
    server 127.0.0.1:8001;
}
server {
    listen      8000;
    charset     utf-8;
    client_max_body_size 75M;
    location /media  {
        alias /var/www/media;
    }
    location /static {
        alias /var/www/static;
    }
    location / {
        uwsgi_pass  django;
        include     /path/to/mysite/mysite/uwsgi_params;
    } 
}
```

**Enjoy Tartan!**