Pour ceux qui souhaitent continuer ce projet

### Description

Ce projet fournit un simple jeu de programmation pour apprenti pythoniste. Vous créez un compte et obtenez ainsi un tank avec le plus basique des équipements et un intelligence artificielle qui vous aide a controler votre tank au combat. vous pouvez éditer cette IA avec des fonctions prédéfinies qui vous sont présentés dans l'aide de jeu dans le coin en haut a droite. Quand vous commencez un combat, le système va vous attribuer un adversaire aléatoire. A la fin du combat, vous obtenez un certain montant de points que vous ayez gagné ou perdu.

### Techniques

Ce projet a été créé en utilisant Python3, Django, Django channels, Materialize + Jquery + WebSocket + html5 for frontend, PostgreSQL et a été déployé via Nginx, redis, supervisord sur un serveur debian.

### Architecture

-- WebPyRobot/ : Root dir

---- backend/ : app dir. backend/frontend code are here

---- conf/ : this dir contains all configuration files to deploy the project to production

---- WebPyRobot/ : Django settings dir of the project

-------- development.py: for local development only

-------- production.py: for production

-------- settings.py: base settings of the project

---- manage.py : django command file for depvelopment

---- prod_manage.py : django command file for deployment

---- requirements.txt : python dependencies of the projects

---- init.sh : for lazy users who want to install the project on their machine.

---- run.sh : run the project for lazy users. After running this file, go to localhost:8000 and enjoy!

### Ce que nous avons fait

- refonte graphique du site
- correction des formulaires
- mise en place d'une interface plus pratique
- mise a jour des librairies
- vidéo tutoriel du site et du jeu

### Prochains objectifs 
- une liste d'amis
- changer la barre de vie
- pouvoir choisir son adversaire en entrainement
- ajouter des obstacles sur le terrain