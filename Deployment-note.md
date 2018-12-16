## URL
http://maturepyrobot.com/

## Contact
contactmaturepyrobot@gmail.com

## Serveur
- Google Cloud Compute Engine n1-standard-1 (RAM: 3.75GB, Hdd: 10GB, 1 CPU)
- Debian 9 (stretch)

## Prérequis :
- Python3.6.2 (/usr/local/bin/python3.6 - /usr/local/lib/python3.6 - build from source)
- pip3 (/usr/local/lib/python3.6/bin/pip - $ python3.6 get_pip.py)
- PostgreSQL (docker, postgres, version 9.6.5)
- Nginx (1.10.3 - $ sudo apt-get install nginx-full)
- uWsgi (2.0.15 - /usr/local/lib/python3.6/bin/uwsgi - sudo pip36 install uwsgi )
- supervisord (/etc/supervisor - $ sudo apt-get install supervisor)

  L'installation des librairies suivantes est incluse dans le fichier init.sh

- Django==2.0.5
- Pillow==4.2.1
- psycopg2==2.7.3.2
- channels==1.1.8
- django-pure-pagination==0.3.0
- asgi-redis==1.4.3
- django-ckeditor==5.3.1
- django-crontab==0.7.1
- twisted
## Installation : 

Afin de déployer ce logiciel, il vous suffit de lancer le fichier init.sh (uniquement au premier lancement) afin d'installer les librairies nécessaires. le lancement du serveur se fait via le fichier run.sh qui lancera le serveur sur votre serveur local sur le port 8000.




