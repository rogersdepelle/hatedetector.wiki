### Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 16.04

```
/webapps
  /hatedetector                    
    /venv                # Virtualenv
    /project             # Project Settings Folder
      /static
      /media
      /settings
        init.py          # "from prod import *"
        prod.py          # Settings Prod
        dev.py           # Settings Dev
        main.py          # Settings Main
      /requeriments
        main.txt         # Requeriments Main
        prod.txt         # Requeriments Prod
    ...
```

### Basic packages
```
locale-gen en_US en_US.UTF-8 pt_BR.UTF-8
dpkg-reconfigure locales
apt-get update
apt-get upgrade
apt-get install htop python3-pip python3-dev libpq-dev postgresql postgresql-contrib nginx libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
```

### PostgreSQL
```
sudo -u postgres psql
CREATE DATABASE hatedetector;
CREATE USER hatedetector WITH PASSWORD '!@Hd10#$';
ALTER ROLE hatedetector SET client_encoding TO 'utf8';
ALTER ROLE hatedetector SET default_transaction_isolation TO 'read committed';
ALTER ROLE hatedetector SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE hatedetector TO hatedetector;
\q
```

### SSH
```
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub
```

### Clone Repository
```
mkdir /webapps
cd /webapps
git clone git@github.com:rogersdepelle/hatedetector.git
cd hatedetector
git fetch
git checkout production
```

### Virtualenv
```
pip3 install virtualenv
pip3 install --upgrade pip
virtualenv venv
source venv/bin/activate
mkdir logs
```

### Setup and Test Aplication
```
pip install -r project/requirements/prod.txt
cat /dev/urandom | tr -cd '!@#$%^&*(-_=+)a-z0-9' | head -c 50 > project/secret_key.txt
./manage.py makemigrations
./manage.py migrate
./manage.py loaddata project/fixtures/initial_data.json
ufw allow 8000
./manage.py runserver 0.0.0.0:8000
gunicorn --bind 0.0.0.0:8000 project.wsgi:application
deactivate
ufw delete allow 8000
```

### User
```
groupadd --system webapps
useradd --system --gid webapps --home /webapps/hatedetector/ hatedetector
chown -R hatedetector:users /webapps/hatedetector/
```

### Gunicorn
Local: */etc/systemd/system/gunicorn_hatedetector.service*
```
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=hatedetector
Group=www-data
WorkingDirectory=/webapps/hatedetector
ExecStart=/webapps/hatedetector/venv/bin/gunicorn --workers 3 --bind unix:/webapps/hatedetector/project/hatedetector.sock project.wsgi:application

[Install]
WantedBy=multi-user.target
```
**Start**
```
systemctl daemon-reload
systemctl start gunicorn_hatedetector
systemctl enable gunicorn_hatedetector
systemctl status gunicorn_hatedetector.service
```

### Nginx
Local: */etc/nginx/sites-available/hatedetector*
Change server_name for test
```
server {
    listen 80;
    server_name www.hatedetector.tk hatedetector.tk;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /webapps/hatedetector/project;
    }
    location /media/ {
        root /webapps/hatedetector/project;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/webapps/hatedetector/project/hatedetector.sock;
    }
}

```
**Start**
```
ln -s /etc/nginx/sites-available/hatedetector /etc/nginx/sites-enabled
nginx -t
systemctl restart nginx
ufw allow 'Nginx Full'
```