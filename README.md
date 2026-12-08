# TP final 3IW · ESGI — le projet Laravel

Code de départ de l'épreuve finale du cours **Docker — De zéro à Docker Compose**.
L'énoncé complet est distribué à part (`Epreuve_finale.pdf`).

C'est une application Laravel 12 avec authentification (Laravel Breeze, Blade) :
page d'accueil, inscription, connexion, tableau de bord et profil. Elle utilise une base
**MySQL**.

Le dépôt ne contient **aucun fichier Docker** : c'est à vous de les écrire.

## Ce qui vous est fourni

| Élément | Rôle |
|---|---|
| L'application Laravel | À faire tourner telle quelle, sans modifier le code (sauf `welcome.blade.php`, étape 5) |
| `.env.example` | Modèle de configuration, à dupliquer en `.env` et à compléter (étape 4) |
| `conf/php-fpm/www.conf` | Configuration du serveur applicatif PHP-FPM, à intégrer à votre image PHP |

## Ce dont l'application a besoin

- PHP 8.2 ou plus, avec les extensions `pdo_mysql`, `mbstring`, `xml`, `bcmath`, `zip`, `intl`
- Composer
- Node.js 20 ou plus et npm
- MySQL 8

## Les commandes de démarrage

À exécuter, dans cet ordre, sans intervention humaine (étape 3) :

```bash
composer install
npm install && npm run build
php artisan key:generate
php artisan migrate:fresh --seed
```

Le seed crée un compte de test : `test@example.com` / `password`.

## Vérifier

- `/` : page d'accueil, avec les liens **Log in** et **Register** en haut à droite
- `/register` puis `/login` : inscription et connexion
- `/dashboard` : accessible une fois connecté

## Étape 7 — Aller plus loin

### Accès

| URL | Service |
|---|---|
| http://site1.localhost | Site 1 (nginx1 → php1) |
| http://site2.localhost | Site 2 (nginx2 → php2) |
| http://mail.localhost | Interface Mailpit (mails envoyés par l'application) |
| http://traefik.localhost | Tableau de bord Traefik |

Les noms en `*.localhost` pointent automatiquement vers la machine locale dans les navigateurs : aucune modification du fichier `hosts` n'est nécessaire.

### Traefik : reverse proxy devant les deux sites

**Pourquoi.** Sans reverse proxy, chaque site doit publier son propre port sur la machine hôte (`8081`, `8082`…), et les utilisateurs doivent les connaître. Avec Traefik :

- **un seul point d'entrée** : seul le port `80` est publié, les conteneurs nginx ne sont plus exposés directement et ne sont joignables que par le réseau Docker ;
- **un routage par nom de domaine** : la règle `Host()` envoie `site1.localhost` vers `nginx1` et `site2.localhost` vers `nginx2`, ce qui correspond à un vrai déploiement multi-sites ;
- **un accès unifié aux outils** : l'interface Mailpit et le tableau de bord Traefik passent par le même point d'entrée ;
- **la journalisation centralisée** : les access logs de toutes les requêtes sont visibles avec `docker compose logs traefik`.

**Choix techniques.**

- **Image construite par nous** ([docker/traefik/Dockerfile](docker/traefik/Dockerfile)) : une base `alpine` dans laquelle on télécharge le binaire officiel de Traefik à une version figée (`TRAEFIK_VERSION`), puis on copie la configuration. La configuration fait partie de l'image, il n'y a rien à monter au lancement.
- **Provider « fichier » plutôt que provider Docker** : les routes sont déclarées dans [docker/traefik/dynamic.yml](docker/traefik/dynamic.yml) au lieu d'être découvertes via des labels. Cela évite de monter le socket Docker (`/var/run/docker.sock`) dans le conteneur : un conteneur qui a accès au socket peut piloter tout le démon Docker de l'hôte, ce qui est un risque de sécurité important. Ce choix évite aussi les incompatibilités entre certaines versions de Traefik et l'API de Docker Engine 29.
- **Configuration statique** dans [docker/traefik/traefik.yml](docker/traefik/traefik.yml) : point d'entrée `web` sur le port 80, tableau de bord activé, access logs activés.

### Mailpit : attrape-mails

**Pourquoi.** L'application envoie de vrais e-mails : réinitialisation du mot de passe (« Forgot your password? ») et vérification de l'adresse e-mail (Laravel Breeze). Avec la configuration par défaut (`MAIL_MAILER=log`), ces mails sont seulement écrits dans les logs et on ne peut pas suivre le lien qu'ils contiennent. Mailpit est un faux serveur SMTP qui intercepte tous les mails, sans jamais les envoyer à de vraies adresses, et les affiche dans une interface web. On peut donc tester le parcours complet de réinitialisation du mot de passe sans risque d'envoyer un mail à un vrai utilisateur.

**Choix techniques.**

- **Image construite par nous, depuis les sources** ([docker/mailpit/Dockerfile](docker/mailpit/Dockerfile)), en build multi-stage :
  1. `source` : clone du dépôt officiel de Mailpit à une version figée (`MAILPIT_VERSION`) ;
  2. `ui` : compilation de l'interface web avec Node.js ;
  3. `build` : compilation du binaire Go, statique (`CGO_ENABLED=0`) et allégé (`-s -w`) ;
  4. image finale `alpine` qui ne contient que le binaire.

  Les outils de compilation (Node, Go, git) restent dans les étapes intermédiaires et ne se retrouvent pas dans l'image finale, qui reste légère.
- **Branchement sur Laravel uniquement par le `.env`**, sans modifier le code de l'application :

  ```dotenv
  MAIL_MAILER=smtp
  MAIL_HOST=mailpit
  MAIL_PORT=1025
  ```

  `mailpit` est le nom du service dans `compose.yaml`, résolu par le DNS interne de Docker. Le port SMTP `1025` n'est pas publié sur l'hôte : seuls les conteneurs PHP l'utilisent.

### Tester

1. Ouvrir http://site1.localhost puis http://site2.localhost : chaque site affiche le serveur qui le sert.
2. Sur la page de connexion, cliquer sur **Forgot your password?** et saisir `test@example.com`.
3. Ouvrir http://mail.localhost : le mail de réinitialisation y apparaît, et son lien fonctionne.
