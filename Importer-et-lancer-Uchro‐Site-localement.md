Ce guide vise à expliquer comment importer **Uchro-Site** afin de le tester localement sur un serveur **Django**.

1. Se placer dans le dossier local hébergeant votre projet GitHub (ex: Documents/GitHub/UchroSite). S'il n'existe pas, le créer.
2. S'assurer que celui-ci est vide (ou, contenant uniquement le .git).
3. Créer un environnement virtuel: lancer l'invite de commande dans le dossier, et exécuter "`python -m venv _virtual_env_`" (ici, _virtual_env_ = Django).
4. Activer l'environnement virtuel: exécuter "`.\Django\Scripts\activate.bat`" (sous Windows) ou "`source ./Django/bin/activate`" (sous Unix/MacOS).
5. Installer Django: exécuter "`python -m pip install Django`".
6. Installer dotenv: exécuter "`python -m pip install dotenv`".
7. Créer un projet Django: exécuter "`django-admin startproject _project_name_`" (ici, _project_name_ = UchroProject).
8. Se placer dans le dossier du projet: exécuter "`cd UchroProject`".
9. Lancer le serveur: exécuter "`python manage.py runserver`".
10. Couper le serveur (usuellement, Ctrl+C).
11. Fetch le contenu de la branch (qui complètera les fichiers manquants).

**Félicitations**, vous avez terminé !
Assurez-vous de:
1. Créer un fichier .env dans ./UchroProject/UchroProject, avec le contenu "`SECRET_KEY='your_secret_key'`" (voir [Django - Secret Key](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/#secret-key)).
2. Relancer le serveur via "python manage.py runserver".

**ATTENTION**
Ce déploiement ne doit être utilisé que de façon locale, et n'est pas adapté à la production (voir [Django - Deployment Checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)).