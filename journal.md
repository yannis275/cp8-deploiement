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
