# Journal de déploiement CP8

## Étape 1 – Préparation de l'environnement

- Répertoire : `/home/abzya`
- Commande : `pwd`
- Rôle : vérifier le répertoire courant.
- Observation : répertoire personnel `/home/abzya`

- Commandes : `ls`, `ls -l`
- Rôle : vérifier le contenu du dossier.
- Observation : dossier vide (`total 0`)

- Commande : `echo $?`
- Rôle : vérifier le code de retour
- Observation : `0`

- Commande : `docker compose version`
- Observation : Docker Compose v5.5.0.

- Commande : `curl --version`
- Observation : curl 8.18.0.

## Étape 2 – Récupération du dépôt de référence

- Répertoire : `/home/abzya/cp8`
- Commande : `git clone https://github.com/docker/awesome-compose.git`
- Rôle : récupérer le dépôt de référence

- Commande : `git checkout 2fee7d3e736cd8a6576bdbc8ac8b85508b5f5959`
- Rôle : sélectionner la révision demandée
- Observation : HEAD détachée, révision sélectionnée

- Commande : `git status`
- Rôle : vérifier l'état du dépôt
- Observation : indique une HEAD détachée sur 2fee7d3

- Commande : `git log`
- Rôle : consulter l'historique des commits
- Observation : premier commit affiché : 2fee7d3e736cd8a6576bdbc8ac8b85508b5f5959

## Étape 3 – Création du dépôt personnel

- Dépôt GitHub : cp8-deploiement
- Visibilité : public
- Répertoire : `/home/abzya/cp8`

- Commande : `git clone https://github.com/yannis275/cp8-deploiement.git`
- Rôle : récupérer le dépôt personnel

- Commande : `cd cp8-deploiement`
- Rôle : entrer dans le dépôt personnel

- Commande : `ls`
- Rôle : vérifier les fichiers présents
- Observation : README.md présent

- Commande : `git status`
- Rôle : vérifier l'état du dépôt

## Étape 4 – Lecture des fichiers

### compose.yaml

- Le service `web` construit l'image depuis le dossier `app`
- Le port 80 de l'hôte est relié au port 80 du conteneur
- Le dossier `./app` est monté dans `/var/www/html/` avec un bind mount

### app/Dockerfile

- L'image utilisée est `php:8.5-apache`
- L'étape de construction utilisée par Compose est `builder`
- L'étape `dev-envs` installe Git et configure l'utilisateur `vscode`

### app/index.php

- Le fichier affiche le message 'Hello World!' dans une balise `<h1>`

## Étape 5 – Démarrage de l'application

- Commande : 'docker compose up -d'
- Observation : conteneur démarré en arrière-plan

- Commande : 'docker compose ps'
- Observation : conteneur 'apache-php-web-1' en fonctionnement (Up), port '80:80'

- Commande : 'docker compose logs'
- Observation : Apache 2.4.72 et PHP 8.5.14 démarrés correctement, avertissement concernant le ServerName

## Étape 6 – Tests HTTP

- Commande : 'curl -i http://localhost'
- Observation : réponse HTTP '200 OK', affichage de 'Hello World!'

- Commande : 'echo $?'
- Observation : code de sortie '0'

- Commande : 'curl -i http://localhost/inexistant.php'
- Observation : réponse HTTP '404 Not Found'

- Commande : 'echo $?'
- Observation : code de sortie '0'. La requête a abouti malgré la réponse HTTP 404

## Étape 7 - Explication du port 80;80

le premier port 80 correspond au port de l'hôte
le deuxième port 80 correspond au port du conteneur
cela permet d'accéder à Apache depuis mon navigateur avec localhost

## Étape 8 – Incidents rencontrés

- j'ai rencontré un problème de permission avec Docker
- j'ai ajouté mon utilisateur au groupe docker puis redémarré Ubuntu
- j'ai également dû configurer mon identité Git et utiliser un token GitHub pour faire le push
- après ces corrections, les commandes ont fonctionné
