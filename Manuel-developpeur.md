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

## 3.2 Architecture et structure du projet

### 3.2.1 Architecture du projet

L'architecture de notre projet ressemble à ceci :

![Swissdle architecture](https://github.com/HE-Arc/Swissdle/assets/82332623/3d3467cd-d6e3-437e-920d-6b14493d16e5)

### 3.2.2 Structure du projet

Le projet contient les dossiers suivants:
- `backend-laravel` -> Contient le code source du backend de l'application, développé avec le framework Laravel, qui gère la logique métier, les bases de données, et les routes de l'API.
- `frontend-vue` -> Comprend le code source du frontend de l'application, construit avec le framework Vue.js, responsable de l'interface utilisateur et des interactions avec l'utilisateur.
- `data` -> contient des fichiers de données utilisés pour traiter et consolider des informations sur les villes Suisses et leurs caractéristiques.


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

Installez les dépendances nécessaires :
```bash
npm install
```

### 3.6.3 Lancer le frontend

lancez le mode de développement avec la commande :
```bash
npm run serve
```

Assurez-vous d'avoir [Node.js](https://nodejs.org/) installé sur votre machine avant d'exécuter ces commandes. Le processus d'installation des dépendances peut prendre quelques instants. Une fois terminé, le Frontend sera accessible en mode développement.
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

1. La première s'occupe de renvoyer toute ressource commençant par `/api` vers le backend laravel.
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



Premièrement, se déplacer dans le repository et *reset* l'état des fichiers au derniers *commit* afin de pouvoir *pull* :
```bash
cd ./project/Swissdle
git checkout .
git pull origin main
```

Ensuite, recréer la base de données : 
```bash
php artisan db:wipe --force
php artisan migrate --force
php artisan db:seed --force
```
>💡 Comme aucune donnée utilisateur n'est stocké, il a été choisi de recréer complètement la base de données à chaque déploiement.

Puis, composer et génération de la documentation Swagger :

```bash
composer install
php artisan vendor:publish --provider "L5Swagger\L5SwaggerServiceProvider"
php artisan l5-swagger:generate
```

Ensuite, le frontend : 
```bash
npm install
npm run build
```

Et pour finir, le crontab qui va s'occuper de mettre en place une tâche qui va s'éxecuter toutes les 5 minutes (interval de 5 minutes choisis pour tester l'application).

```bash
(crontab -l && crontab -r) || echo '*/5 * * * * cd /home/laravel/project/Swissdle/backend-laravel 
/usr/local/bin/php artisan schedule:run >> /home/laravel/project/Swissdle/cron.log' | crontab"
```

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

## 6.1 Routes

Routes définis dans `routes/api.php` :

```php
Route::get('/ville/today', [VilleController::class, 'today']);
Route::get('/villes', [VilleController::class, 'all']);
Route::get('/ville/guess/{id}', [VilleController::class, 'guess']);
```

1. **GET `/ville/today`** : Cette route appelle la méthode `today` du `VilleController` pour obtenir les informations de la ville du jour.

2. **GET `/villes`** : En utilisant la méthode `all` du `VilleController`, cette route fournit la liste complète de toutes les villes enregistrées dans la base de données.

3. **GET `/ville/guess/{id}`** : Cette route appelle la méthode `guess` du `VilleController` et va permettre de comparer une ville identifié par son Id à la ville du jour pour ensuite retourner des informations de comparaison.

## 6.2 Comparateur de ville

La classe `CityComparator` qui se trouve dans `app/Utility/` permet de comparer une ville (donnée par son Id) à la ville du jour.

```php
public function compareToToday($guessedId)
{
   $current = Cycle::getCurrentVille();
   $guessedCity = Ville::with('canton')->
        where('id', $guessedId)->firstOrFail();

   return [
        'city' => $guessedCity,
        'canton_diff' =>  $current->canton_id == $guessedCity->canton_id ,
        'pop_diff' => $current->population <=> $guessedCity->population,
        'lang_diff' => self::compareLang($guessedCity, $current),
        'position_diff' => self::comparePosition($guessedCity, $current)
     ];
}
```

- Pour comparer les cantons, on check simplement si les ids du canton de la ville du jour et la ville deviné sont les mêmes.
- Pour comparer la population, on retourne -1, 0 ou 1 si la population de la ville du jour est plus petite, égal, ou plus grande à la ville deviné.
- Pour comparer les langes, on apelle la méthode `compareLang` qui va retourner le nombre de langues qui diffère entre la ville du jour et la ville deviné.
- Pour comparer la position, on utilsie la méthode `comparePosition` qui fait appelle à une classe de Math qui contient des méthodes pour obtenir la distance et la direction entre 2 coordonnées géographiques.


### 6.2.1 Classe Math custom

Classe utilitaire réalisée dans le but de comparer 2 coordonnées géographique afin d'obtenir la distance les séparant (en km) et la direction (en degré) de l'une vers l'autre.
Cette classe se trouve dans le dossier `app/Utility` :

```php
<?php

namespace App\Utility;

class Math 
{
    public static $earthRadius = 6371;

    public static function distance($lat1, $lon1, $lat2, $lon2)
    {
        $lat1 = deg2rad($lat1);
        $lon1 = deg2rad($lon1);
        $lat2 = deg2rad($lat2);
        $lon2 = deg2rad($lon2);

        $latDiff = $lat2 - $lat1;
        $lonDiff = $lon2 - $lon1;

        $a = sin($latDiff / 2) ** 2 + cos($lat1) * cos($lat2) * sin($lonDiff / 2) ** 2;
        $c = 2 * atan2(sqrt($a), sqrt(1 - $a));

        $distance = self::$earthRadius * $c;

        return $distance;
    }

    public static function direction($lat1, $lon1, $lat2, $lon2)
    {
        $lat1 = deg2rad($lat1);
        $lon1 = deg2rad($lon1);
        $lat2 = deg2rad($lat2);
        $lon2 = deg2rad($lon2); 
        
        $lonDiff = $lon2 - $lon1;
        
        $y = sin($lonDiff) * cos($lat2);
        $x = cos($lat1) * sin($lat2) - sin($lat1) * cos($lat2) * cos($lonDiff);

        $bearing = atan2($y, $x);
        $bearing = rad2deg($bearing);

        $bearing = ($bearing + 360) % 360;
    
        return $bearing;
    }
}
```

## 6.3 Création du cycle

![273969223-fce5fb66-e7b3-4225-affc-b78602beefdd](https://github.com/HE-Arc/Swissdle/assets/31961104/50cb7724-7040-4de2-81dd-087439482fff)

```php
public static function generateCycle()
{
    $villes_ids = Ville::get()->pluck('id')->toArray();

    shuffle($villes_ids);

    $formatted_ids = implode(self::$delimiter, $villes_ids);

    $count = count($villes_ids);
    $index = 0;

    return Cycle::create(array(
        'shuffledList' => $formatted_ids,
        'index' => $index,
        'count' => $count
    ));
}
```

La méthode generateCycle est une fonction statique qui génère un nouveau cycle de villes. Elle commence par récupérer et mélanger les identifiants (id) de toutes les villes enregistrées, puis les transforme en une chaîne de caractères formatée. Enfin, elle crée et retourne un nouvel objet Cycle avec la liste mélangée des identifiants, un index initialisé à 0, et le nombre total de villes.

Puis, périodiquement, un job s'occupe d'incrémenter l'index du cycle pour changer la ville du jour :

```php
public function handle(): void
{
    $cycles = Cycle::get();

    if($cycles->isEmpty())
    {
        Cycle::generateCycle();
        return;
    }

    $cycle = $cycles->first();

    $cycle->index += 1;

    if($cycle->index >= $cycle->count)
    {
        $cycle->delete();
        Cycle::generateCycle();
        return;
    }

    $cycle->save();
}
```

Pour récupérer la ville d'un jour à partir d'un cycle :

```php
public static function getCurrentVille()
{
    // Get cycle
    $cycles = self::get();

    // If no cycle, generate one
    $cycle = $cycles->isEmpty() ? self::generateCycle() : $cycles->first();

    // Decode shuffledList
    $villes_ids = explode(self::$delimiter, $cycle->shuffledList);

    // Get the ville id according to the index of the cycle
    $current_ville_id = $villes_ids[$cycle->index];

    // Get the ville
    $ville = Ville::where('id', $current_ville_id)->firstOrFail();

    // Return it
    return $ville;

}
```

La méthode getCurrentVille récupère la ville actuelle dans un cycle. Si aucun cycle n'existe, elle en génère un nouveau; sinon, elle utilise le premier cycle disponible. Elle détermine la ville actuelle en utilisant l'index du cycle pour sélectionner un ID de ville dans la liste mélangée, puis retourne les détails de cette ville.

# 7. Frontend

Le Frontend de l'application est développé en utilisant Vue.js. Le code est organisé en composants pour une structure modulaire et facile à maintenir. Un service nommé "CityService" est également utilisé pour gérer les données liées aux villes.

Lors

## 7.1 Structure du Frontend

Voici l'arborescence des fichiers et dossiers du Frontend Vue.js :

- **node_modules/** : Contient les dépendances installées par npm.
- **public/** : Contient les fichiers statiques qui seront servis directement (par exemple, favicon.ico).
- **src/** : C'est le répertoire principal du code source de l'application.
  - **assets/** : Contient des fichiers statiques tels que des images ou des icônes.
  - **components/** : Contient les composants réutilisables de l'application.
  - **fonts/** : Contient les polices de caractères utilisées dans l'application.
  - **services/** : Contient les services qui gèrent la logique métier et la gestion des données.
  - **styles/** : Contient les fichiers de styles CSS de l'application.
  - **App.vue** : Le composant racine de l'application Vue.js.
  - **main.js** : Le point d'entrée de l'application Vue.js.
- **.env.development** : Fichier de configuration des variables d'environnement pour le mode développement.
- **.env.production** : Fichier de configuration des variables d'environnement pour le mode production.
- **jsconfig.json** : Configuration du projet pour les fichiers JavaScript.
- **package-lock.json** : Fichier généré par npm pour verrouiller les versions des dépendances.
- **package.json** : Fichier de configuration npm contenant les dépendances et les scripts.
- **vue.config.js** : Configuration de Vue.js pour le build et le déploiement de l'application.

## 7.2 Composants

Les composants Vue.js sont des éléments fondamentaux dans le développement d'applications Vue. Ils permettent de diviser l'interface utilisateur en parties réutilisables, facilitant ainsi la gestion et la maintenance du code.

### 7.2.1 Structure d'un composant

Un composant Vue.js est généralement composé de trois sections principales : `template`, `script`, et `style`.

Exemple de component : 

```html
<template>
  <!-- La section "template" contient le HTML du composant -->
  <div>
    <!-- Contenu HTML du composant -->
  </div>
</template>

<script>
  // La section "script" contient la logique JavaScript du composant
  export default {
    name: "NomDuComposant",
    data() {
      return {
        // Données du composant
      };
    },
    methods: {
      // Méthodes du composant
    },
    // Autres options du composant (mounted, computed, etc.)
  };
</script>

<style scoped>
  /* La section "style" contient le CSS du composant (avec "scoped" pour limiter la portée aux éléments du composant) */
  /* Styles CSS spécifiques au composant */
</style>

```

### 7.2.2 Importation de composant

Pour importer un composant dans un autre composant, on peut utiliser l'instruction `import` dans la section `script` du composant qui souhaite utiliser le composant importé.

```javascript
<script>
  // Import du composant "AutreComposant" depuis le fichier "AutreComposant.vue"
  import AutreComposant from "@/components/AutreComposant.vue";

  export default {
    components: {
      // Enregistrement du composant importé pour l'utiliser dans le template
      AutreComposant,
    },
    // ... autres options du composant
  };
</script>
```

On peut ensuite utiliser le composant importé dans la section template du composant actuel comme s'il s'agissait d'un élément HTML ordinaire.

```html
<template>
  <div>
    <AutreComposant />
    <!-- Autres éléments du template -->
  </div>
</template>

```

Cela permet d'organiser le code en composants réutilisables et de les importer dans d'autres parties de l'application.

## 7.3 CityService

Le service "CityService" est responsable de la gestion des données liées aux villes. Il peut inclure des méthodes pour récupérer des informations sur les villes, effectuer des mises à jour, etc. Voici un exemple de son utilisation dans un composant Vue :

```javascript
// Dans un composant
import CityService from '@/services/CityService';

export default {
    data() {
        return {
            cities: [],
        };
    },
    mounted() {
        // Exemple de récupération des villes
        this.cities = CityService.getCities();
    },
};
```

## 7.4 Fichiers .env.xxx

Pour gérer les configurations spécifiques au développement et à la production, le Frontend utilise des fichiers `.env.development` et `.env.production`. Ces fichiers contiennent des variables d'environnement pour l'url des appels sur le backend.

.env.development

```bash
VUE_APP_API_ENDPOINT=http://localhost/api/
```

.env.production

```bash
VUE_APP_API_ENDPOINT=/api/
```

Dans le code Vue.js, ces variables peuvent être accédées via `process.env.VUE_APP_VARIABLE_NAME`, exemple :
```javascript
data() {
    return {
      apiBaseUrl: process.env.VUE_APP_API_ENDPOINT,
      ...
    };
  },
```

On a du faire ces manipulations car si on prend l'url de production pour le developpement le port sera rajouté à l'url et l'appel sur l'api ne fonctionnera pas.

## 7.5 Requêtes Axios

Pour effectuer des requêtes HTTP depuis le frontend vers notre backend, on utilise la bibliothèque Axios. Voici un exemple de fonction qui utilise Axios pour récupérer des données depuis notre backend :

```javascript
// Importation de la bibliothèque Axios
import axios from 'axios';
import CityService from '@/services/CityService';

// ...

setCities() {
  try {
    // Utilisation de Axios pour effectuer une requête GET
    axios.get(this.apiBaseUrl + this.apiGetCities).then((response) => {
      // Traitement des données reçues, ici en utilisant CityService pour définir les villes
      CityService.setCities(response.data);
    });
  } catch (err) {
    // Gestion des erreurs
    alert(err);
    console.log(err);
  }
}
```

## 7.6 Scripts

Les scripts définis dans le fichier `package.json` facilitent l'exécution de différentes tâches liées au développement, à la construction, et à la maintenance de l'application. Voici une explication des scripts spécifiés dans le fichier `package.json` de notre projet "frontend-vue" :

- **serve** : Lance le serveur de développement à l'aide de `vue-cli-service serve`. Cela permet de développer et tester l'application localement. On peut accéder à l'application via le navigateur à l'adresse `http://localhost:8080` (par défaut).

- **build** : Utilise `vue-cli-service build` pour créer une version optimisée et prête à être déployée de l'application. Les fichiers résultants sont généralement placés dans le répertoire `dist/`.

- **lint** : Exécute `vue-cli-service lint` pour lancer le linter ESLint. Cette tâche permet de détecter et de corriger les erreurs de style dans le code, suivant les règles définies dans le fichier de configuration ESLint.

Pour exécuter ces scripts, il faut utiliser la commande `npm run [nom du script]` dans le terminal. Par exemple, pour lancer le serveur de développement, il faut lancer `npm run serve`. De même, pour construire l'application, il faut lancer `npm run build`.

# 8. Bugs connus / failles connues

## 8.1 Triche possible

Actuellement, les images des villes sont extraites de Wikipedia. Cependant, l'URL de la source n'est pas dissimulée, ce qui signifie qu'un joueur peut inspecter le site et découvrir le nom de la ville en examinant le lien.

Exemple de balise `img` :

```html
<img 
    data-v-669ed5bb="" src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Schwyz.jpg" alt="Ville du jour">
```

Dans cet exemple, la ville du jour est clairement identifiée comme étant Schwyz.

### 8.1.1 Solution

Une solution envisageable serait de ne pas utiliser des images provenant de Wikipedia, mais plutôt de choisir des sources telles que Pinterest ou d'autres sites de photographie. De plus, stockez les images avec des noms génériques ne révélant aucune information sur la ville.