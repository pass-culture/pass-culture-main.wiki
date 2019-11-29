## Setup de votre poste
### Installer les librairies
- [NVM](https://github.com/creationix/nvm) (Node Version Manager)
  - `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash`
- [Node](https://nodejs.org/en/download/)
  - `nvm install 8.15.1`
  - `nvm use 8.15.1`
- [Yarn](https://yarnpkg.com/lang/fr/docs/install/)
  - `brew install yarn --without-node` (MacOS)
  - `sudo apt install --no-install-recommends yarn` (Linux)
- GPG (outil de (dé)chiffrement)
  - [GPG Suite](https://gpgtools.org/) (MacOS)
  - `sudo apt install gpg` (Linux)

### Installer les CLI
- Netlify
  - `npm install -g netlify-cli@1.2.3`
- Scalingo
  - `curl -O https://cli-dl.scalingo.io/install && bash install`

### Créer les variables d'environnement

Dans le fichier .bashrc ou .zshrc selon votre terminal, ajouter les variables d'environnement nécessaires au bon fonctionnement de l'API, Mailjet, paiement, GPG... (**demander les valeurs à un membre de l'équipe**).  
Cette liste doit correspondre à [celle du docker-compose](https://github.com/betagouv/pass-culture-main/blob/master/docker-compose.yml).  
Il faut y ajouter aussi `PC_GPG_PRIVATE` pour extraire `private.tar.gz.gpg`.

### Installer l'ensemble des projets
1. `git clone git@github.com:betagouv/pass-culture-main.git pass-culture`
2. `cd pass-culture`
3. `git submodule update --init --recursive`
4. `./pc symlink`
5. `pc install`

### Lancer les applications
#### API
- `pc start-backend`
- Si tout c'est bien passé, vous devriez avoir comme dernière ligne `Debugger PIN: XXX-XXX-XXX`
- Tester `http://localhost/` et vous devriez voir un JSON avec `Header non autoris\u00e9`

#### L'application web
- `pc sandbox -n industrial` (pour peupler la BDD)
- `pc start-webapp`
- `http://localhost:3000/` devrait être lancé et fonctionnel
- Connectez-vous avec `pctest.jeune93.has-booked-some@btmx.fr` et `user@AZERTY123`

#### Le portail pro
- `pc start-pro`
- `http://localhost:3001/` devrait être lancé et fonctionnel
- Connectez-vous avec `pctest.admin93.0@btmx.fr` et `user@AZERTY123`

### Configurer son IDE (Intellij)
#### Importer les projets dans Intellij (3 projets différents)
1. Importer le projet pass-culture/api
2. Importer le projet pass-culture/webapp
3. Importer le projet pass-culture/pro

Les actions suivantes sont requises afin de faire fonctionner l'API
- installer Python 3.6 (via marketplace)
- monter un virtualenv ([lien](https://python-guide-pt-br.readthedocs.io/fr/latest/dev/virtualenvs.html)) afin d'avoir un environnement isolé et contextualisé pour les besoins de l'API
- exécuter les commandes suivantes :
1. `pip install virtualenv`
2. `cd pass-culture-main/api`
3. `virtualenv venv -p python3`
4. `source venv/bin/activate`
5. `pip install -r requirements.txt`
6. `pc start-backend`
7. `pc test-backend`
- Pour le projet api, il faut modifier l'interpreter afin de pointer sur celui crée via virtualenv
      -> File/projet stucture et modifier le chemin vers **api/venv/bin/pythonX.X**

### Lancement des tests (API, webapp, pro)
- Point d'attention : l'API et le pro doivent être lancés pour pouvoir lancer les tests
- Step by step
  - Back
    1. `pc start-backend`
    2. `pc test-backend`
  - Front
    1. `pc reset-all-db`
    2. `pc sandbox -n industrial`
    3. `yarn test:unit`
    4. `yarn test:cafe`

## Informations techniques
### Projets
#### [Github - beta.gouv.fr](https://github.com/betagouv/pass-culture-main)
- Le projet est découpé en plusieurs sous modules
  - api
  - pro
  - webapp
- Demander à être ajouté à l'équipe pass Culture dans l'organisation beta.gouv.fr
- Activer l'authentification double facteur

### Intégration continue
#### [Circle CI](https://circleci.com/gh/betagouv)
- C'est la plateforme faisant office d'UDD (usine de développement) de l'ensemble des projets
- Créer un nouveau compte CircleCI via votre compte Github (les jobs seront synchronisés automatiquement)

### Plateformes d'hébergement
#### [Netlify](https://app.netlify.com/)
- C'est la plateforme d'hébergement des 2 applications front : webapp et pro
- Créer un nouveau compte Netlify via votre compte Github
- Demander à être ajouté à tous les projets (8 au total) par un membre de l'équipe

#### [Scalingo](https://my.scalingo.com)
- C'est la plateforme d'hébergement de l'API pass Culture
- Demander à être ajouté à l'ensemble des projets hébergés (dev=testing, staging, integration, demo, prod)
- Activer l'authentification double facteur
- Ajouter sa clé SSH (importer via Github). Attention, Scalingo prend id_rsa par défaut
  - Ajouter votre clé ssh afin de pouvoir effectuer les opérations sur scalingo depuis votre terminal
    - `scalingo keys-add [KEY_NAME] [PUBLIC_KEY]`
  - Si vous souhaitez créer une nouvelle clé
    - `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

### Bibliothèques
#### [Npmjs](https://www.npmjs.com/)
- Cette plateforme permet de livrer les nouvelles versions des bibliothèques partagées et créés pour le projet
  (la-sass-vy, with-login, with-query-router, react-loading-infinite-scroller, redux-react-modals, redux-saga-data...)
- Créer un compte sur Npmjs afin d'avoir accès à ces librairies en détail