## Sommaire
<!-- TOC -->

# 1. Introduction

Cette section est dédiée aux détails techniques du projet Swissdle. Vous trouverez ici les détails nécessaires pour reprendre le projet.

## 1.1 Objectifs

L'objectif de Swissdle est de faire deviner différentes villes de Suisse aux utilisateurs.

L'applicaiton va afficher une ville Suisse à l'écran de l'utilisateur et ce dernier devra essayer de deviner laquelle c'est. Quand l'utilisateur fait une supposition fausse, il verra s'afficher à l'écran plusieurs indices sur la ville à trouver (population, distance avec sa supposition, langue, ...).

Tous les jours, l'utilisateur devra deviner une nouvelle ville.

# 2. Prérequis

Pour réaliser les étapes de mise en place de ce projet, il est nécéssaire d'avoir les soft suivants :

- Docker Desktop
- WSL
- Ubuntu pour Windows

# 3. Mise en place

## 3.1 Clone

Premièrement, cloner le repository.

En http :

```bash
git clone https://github.com/HE-Arc/Swissdle.git
```
ou par ssh :

```bash
git clone git@github.com:HE-Arc/Swissdle.git
```

## 3.2 Structure du projet

Le projet contient les dossiers suivants :

- backend-laravel -->
- frontend-vue -->
- data -->


## 3.3 Démarrer Docker

Si ce n'est pas déjà fait, démarrer Docker.

Lorsque celui-ci à démarrer, vérifier qu'il est bien en mode "Linux Containers".

## 3.4 Ubuntu pour Windows

Ouvrir Ubuntu et se déplacer à l'endroit où le projet a été cloné.

> ℹ️ Pour accéder au disque de la machine "hôte" depuis Ubuntu, se rendre dans le dossier `/mnt` :
>
>```bash
>cd /mnt
>```
> Si l'on liste les sous dossier de ce répertoire, on retrouve nos disques :
>```bash
>ls -la # ou ll
>```
> Sortie :
>```bash
>total 12
>drwxr-xr-x  8 root    root    4096 Dec 10 13:12 .
>drwxr-xr-x 24 root    root    4096 Dec 18 21:18 ..
>drwxrwxrwx  1 thombre thombre  512 Dec 17 20:09 c
>drwxrwxrwx  1 thombre thombre 4096 Dec 13 22:45 d
>drwxrwxrwx  1 thombre thombre 4096 Dec 15 00:10 e
>drwxrwxrwx  2 root    root    4096 Dec 10 13:12 f
>drwxrwxrwt  5 root    root     120 Dec 18 21:18 wsl
>drwxrwxrwt  8 root    root     320 Dec 18 21:18 wslg
>```

## 3.5 Setup du backend laravel

Une fois dans le dossier où le repository a été cloné, se déplacer dans `backend-laravel` :

```bash
cd backend-laravel
```

### 3.5.1 Composer

Obtenir les dépendances du backend laravel avec la commande suivante :
```bash
composer install
```

### 3.5.2 Mise en place du `.env`

Executer la commande suivante :
```bash
cp .env.example .env
```

### 3.5.3 Lancement des conteneurs

>💡 
>Pour pouvoir utiliser sail plus simplement, rajouter un alias dans le `~/.bashrc` :
>```bash
>nano ~/.bashrc
>```
>Ajouter la ligne :
>`alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'`
>à la fin du `~/.bashrc`.\
>Sauvegarder puis quitter l'édition.

Lancer la commande :
```bash
sail up -d
```
### 3.5.4 Création et peuplement de la base de données

Lancer les migrations :
```bash
sail artisan migrate
```

Peupler la base de données :
```bash
sail artisan db:seed
```

## 3.6 Setup du front-end

Revenir à la racine du projet et se déplacer dans le dossier `frontend-vue` :
```bash
cd frontend-vue
```

### 3.6.2 Dépendances npm

### 3.6.3 Lancer le frontend

## 3.7 Accès à l'application en local

Dès maintenant il doit être possible de se rendre sur `localhost:8080` sans rencontrer d'erreurs.

# 4. Git

## 4.1 Méthodologie

Quand il faut ajouter une nouvelle fonctionalité, il faut créer une nouvelle branche sur laquelle travailler. La convention de nommage pour les branches est de mettre le numéro de l'issue à laquelle elle fait référence suivit du nom (ou une abréviation) de l'issue en snake_case.

## 4.2 CI/CD

Un déploiement en production automatisé est mis en place grâce aux Github Actions.

### 4.2.1 Configuration du conteneur

Avant de lancer les premiers déploiements continue, il est important de s'assuer que le conteneur de production est bien configuré.

#### 4.2.1.1 Dossier qui va contenir le projet

Un dossier `Swissdle` existe dans le dossier `/home/laravel/project`.
C'est à l'intérieur de celui-ci que le repository a été cloné.

#### 4.2.1.2 Création du `.env`
Dans le dossier `backend-laravel` du repository, un fichier `.env` contenant la configuration de production est présent.

#### 4.2.1.3 Configuration Nginx

```conf
server {
    listen 80;
    index index.php index.html;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;
    root /home/laravel/project/Swissdle/backend-laravel/public;
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass localhost:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    location ~ ^/api {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location /docs {
        try_files $uri $uri/ /index.php?query_string;
    }

    location / {
        root /home/laravel/project/Swissdle/frontend-vue/dist;
        index index.html;
    }
}
```
Selon cette configuration, le serveur Nginx ira chercher les fichiers demandés par requête HTTP dans le dossier `/home/laravel/project/Swissdle/frontend-vue/dist` qui correspond au frontend Vue de l'application Swissdle.

Deux autres règles sont également présentent :

1. La première s'occupe de renvoyer tout ressource commençant par `/api` vers le backend laravel.
2. La deuxième s'occupe de renvoyer toute les ressources commençant par `/docs` vers le backend laravel. ⚠️ Important pour la page de documentation Swagger.

#### 4.2.1.4 Droit sur le dossier `/storage`
Pour éviter les problèmes de droit d'accès au différents fichiers de logs et autres, la commande suivante a été effectué :
```bash
sudo chmod -R 775 storage/
```

### 4.2.2 Contenu du fichier deploy.yml

```yml
name: Deploy to Container

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Deploy to Container
      run: |
        mkdir ~/.ssh
        touch ~/.ssh/known_hosts
        touch ~/.ssh/pkey
        ssh-keyscan -p ${{ secrets.SECRET_PORT }} ${{ secrets.SECRET_HOST }} >> ~/.ssh/known_hosts
        echo "${{ secrets.SECRET_PRIVATE_SSH }}" > ~/.ssh/pkey
        chmod 600 ~/.ssh/pkey
        eval "$(ssh-agent -s)"
        ssh-add ~/.ssh/pkey
        ssh ${{ secrets.SECRET_USER }}@${{ secrets.SECRET_HOST }} -p ${{ secrets.SECRET_PORT }} "cd ./project/Swissdle && git checkout . && git pull origin main && cd backend-laravel && php artisan db:wipe --force && php artisan migrate --force && php artisan db:seed --force && composer install && php artisan vendor:publish --provider "L5Swagger\L5SwaggerServiceProvider" && php artisan l5-swagger:generate && cd ../frontend-vue && npm install && npm run build && (crontab -l && crontab -r) || echo '*/5 * * * * cd /home/laravel/project/Swissdle/backend-laravel && /usr/local/bin/php artisan schedule:run >> /home/laravel/project/Swissdle/cron.log' | crontab"
```

### 4.2.3 Explications

A chaque `push` sur la branche `main`, le job `deploy` va s'éxécuter.
Son but est de se connecter au conteneur de production et de mettre en place l'application.

#### 4.2.3.1 Connexion

Préparation du dossier `~/.ssh` :

```bash
mkdir ~/.ssh
touch ~/.ssh/known_hosts
touch ~/.ssh/pkey
```

Mise en place de la clé publique et de la clé privé :

```bash
ssh-keyscan -p ${{ secrets.SECRET_PORT }} ${{ secrets.SECRET_HOST }} >> ~/.ssh/known_hosts
echo "${{ secrets.SECRET_PRIVATE_SSH }}" > ~/.ssh/pkey
chmod 600 ~/.ssh/pkey
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/pkey
ssh ${{ secrets.SECRET_USER }}@${{ secrets.SECRET_HOST }} -p ${{ secrets.SECRET_PORT }} "longue liste de commmandes...."
```

>ℹ️ Des secrets ont été mis en place pour l'adresse et le port du conteneur de production ainsi que pour la clé privé pour s'y connecter.

#### 4.2.3.2 Mise en place de l'application (détails de la longue list de commandes)

Premièrement, se déplacer 

# 5. Data

Pour nos données, nous utilisons trois fichiers différents :

1. **city_pics.xlsx**
   - Contient la liste des villes que nous souhaitons inclure dans notre application ainsi qu'une URL vers une image de la ville.
   - Créé par nous-mêmes.

2. **data_population.xlsx**
   - Contient la liste des villes de Suisse avec des informations sur leur population (nous nous intéressons seulement aux informations les plus récentes).
   - Provenance : Confédération suisse ([lien source](https://www.bfs.admin.ch/bfs/fr/home/statistiques/catalogues-banques-donnees/publications/ouvrages-synthese/statistiques-villes-suisses/2021/tableaux-population.assetdetail.16504284.html)).
   - Des modifications ont été apportées car certaines villes/villages n'apparaissaient pas ou n'avaient pas le même nom.

3. **data_swiss_city**
   - Contient des informations concernant différentes villes de Suisse (langue, canton, ...).
   - Provenance : Confédération suisse ([lien source](https://www.swisstopo.admin.ch/en/geodata/official-geographic-directories/directory-towns-cities.html)).

Ces fichiers sont bien remplis, mais présentent un problème majeur : certaines des villes ne sont pas écrites de la même manière dans tous les fichiers. Il est donc nécessaire de les renommer manuellement.

Nous disposons d'un script Python qui se charge de parser les données et de générer un fichier Excel avec toutes les informations que nous souhaitons sur les villes. Une fois le fichier généré, il doit être converti en format JSON en utilisant [ce convertisseur](https://products.aspose.app/cells/conversion/xlsx-to-json). Ensuite, le fichier JSON obtenu doit être déplacé dans le dossier `backend-laravel\database\data` avec le nom "wrong_coord_format_swissdle_data.json".

Après cela, il est nécessaire de lancer le script Python "transform_coordinates.py". Ce script va convertir les coordonnées des villes du format LV95 (système de coordonnées suisse) en format longitude-latitude (WGS84). Une fois cette opération réalisée, un nouveau fichier JSON sera généré. C'est à partir de ce fichier que nous alimentons la base de données.

# 6. Backend

# 7. Frontend

# 8. Bugs connus / failles connues