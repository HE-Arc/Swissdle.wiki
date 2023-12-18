## Sommaire
<!-- TOC -->

# 1. Introduction

Cette section est dédiée aux détails techniques du projet Swissdle. Vous trouverez ici les détails nécessaires pour reprendre le projet.

## 1.1 Objectifs

L'objectif de Swissdle est de faire deviner différentes villes de Suisse aux utilisateurs.

L'applicaiton va afficher une ville Suisse à l'écran de l'utilisateur et ce dernier devra essayer de deviner laquelle c'est. Quand l'utilisateur fait une supposition fausse, il verra s'afficher à l'écran plusieurs indices sur la ville à trouver (population, distance avec sa supposition, langue, ...).

Tous les jours, l'utilisateur devra deviner une nouvelle ville.

# 2. Prérequis

Afin de pouvoir travailler sur l'application ou de faire des tests, il vous faut télécharger ces logiciels :
- git bash
- wsl
- Docker Desktop
- ...

# 3. Mise en place

## 3.1 Clone

Cloner le repo 

```bash
git clone https://github.com/HE-Arc/Swissdle.git
```
ou bien 
```bash
git clone git@github.com:HE-Arc/Swissdle.git
```

## 3.2 Démarer le backend

## 3.3 Démarer le frontend

# 4. Structure du projet

_Insérer une image de la structure du projet_

# 4.1 Git

## 4.1.1 Méthodologie

Quand il faut ajouter une nouvelle fonctionalité, il faut créer une nouvelle branche sur laquelle travailler. La convention de nommage pour les branches est de mettre le numéro de l'issue à laquelle elle fait référence suivit du nom (ou une abréviation) de l'issue en snake_case.

Une fois que la fonctionnalité a été implémentée et que les modifications ont été pushé, il faut retourner sur la branche "dev" puis de faire un git pull --rebase. 
```bash
git pull --rebase origin XX_branch_to_pull_from
``` 
## 4.1.2 CI/CD

### 4.1.2.1 Stage build

### 4.2.2 Mise en place d'un runner Windows

# 5. Datas

# 6. Backend

# 7. Frontend

# 8. Chronophage ou jsp quoi

# 9. Tests

# 10. Améliorations possible

# 11. Bugs connus / failles connues