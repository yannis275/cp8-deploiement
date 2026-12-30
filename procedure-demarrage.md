# Procédure de démarrage – CP8

## 1. Objectif et périmètre

Cette procédure permet de démarrer, vérifier et arrêter l'application Apache/PHP avec Docker Compose

L'application est utilisée uniquement en local avec l'adresse localhost et le port 80

## 2. Prérequis

- Docker Desktop doit être démarré
- Ubuntu doit être ouvert avec WSL2
- Docker Compose doit être installé et fonctionnel
- Git et curl doivent être disponibles
- Le port 80 doit être libre
- L'utilisateur doit avoir les droits nécessaires pour utiliser Docker

## 3. Démarrage de l'application

### Étape 1 : ouvrir le projet

Répertoire : `/home/abzya/cp8/awesome-compose/apache-php`

Commande :

`cd ~/cp8/awesome-compose/apache-php`

Résultat attendu : être dans le dossier apache-php

Vérification :

`pwd`

### Étape 2 : démarrer les conteneurs

Commande :

`docker compose up -d`

Résultat attendu : le conteneur démarre en arrière-plan

Vérification :

`docker compose ps`

Le statut doit afficher `Up`

### Étape 3 : vérifier les logs

Commande :

`docker compose logs`

Résultat attendu : Apache démarre correctement avec PHP

## 4. Tester l'application

Commande :

`curl -i http://localhost`

Résultat attendu :

- Réponse HTTP 200 OK
- Affichage de `<h1>Hello World!</h1>`

Vérification du code de sortie :

`echo $?`

Résultat attendu : `0`

## 5. Arrêt de l'application

Commande :

`docker compose down`

Résultat attendu : les conteneurs sont arrêtés

Vérification :

`docker compose ps`

Le service ne doit plus être en fonctionnement

## 6. Relancer l'application

Commande :

`docker compose up -d`

Résultat attendu : le conteneur démarre à nouveau

Vérification :

`docker compose ps`

Le statut doit afficher `Up`

## 7. Retour à un état propre

Pour arrêter l'application :

`docker compose down`

Cette commande arrête et supprime les conteneurs et le réseau du projet sans supprimer les volumes

## 8. Erreurs possibles et diagnostics

### Erreur 1 : permission denied

Cause possible : l'utilisateur n'a pas les droits nécessaires pour accéder à Docker

Solution : vérifier les groupes avec `groups` et vérifier que `docker` apparaît

### Erreur 2 : port 80 déjà utilisé

Cause possible : un autre service utilise déjà le port 80

Solution : identifier le service qui utilise ce port et demander l'accord du formateur avant toute modification

### Erreur 3 : connexion impossible

Cause possible : Docker Desktop est arrêté ou le conteneur n'est pas démarré

Solution : vérifier Docker Desktop puis utiliser `docker compose ps` et `docker compose logs`

## 9. Limites

L'application est uniquement destinée à une utilisation locale

Elle n'est pas exposée sur Internet et ne contient pas de données réelles
