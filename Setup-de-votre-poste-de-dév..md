# Informations techniques
### Projets
#### Github - beta.gouv.fr ([lien](https://github.com/betagouv/pass-culture-main))
  - le projet est découpé en plusieurs submodules. Les principaux sont : api, webapp, pro
  - demander à être ajouté à la team Pass Culture dans l'organisation beta.gouv.fr
  - activer l'authentification double facteur

### Intégration continue / plateformes d'hébergement
#### Circle CI ([lien](https://circleci.com/gh/betagouv))
  - c'est la plateforme faisant office d'UDD (usine de développement) de l'ensemble des projets
  - créer un nouveau compte CircleCI via votre compte Github (les jobs seront synchronisés automatiquement)

#### Netlify ([lien](https://app.netlify.com/))
- c'est la plateforme d'hébergement des 2 applications front : webapp et pro
- créer un nouveau compte Netlify via votre compte Github
- demander à être ajouté à tous les projets (8 au total) par un membre de l'équipe
- installer la CLI Netlify : `npm install -g netlify-cli@1.2.3`

#### Scalingo ([lien](https://my.scalingo.com))
- c'est la plateforme d'hébergement de l'API Pass Culture
- demander à être ajouté à l'ensemble des projets hébergés (dev=testing, staging, integration, demo, prod)
- activer l'authentification double facteur
- ajouter sa clé SSH (importer via Github). Attention, Scalingo prend id_rsa par défaut

### Librairies
#### Npmjs ([lien](https://www.npmjs.com/))
- cette plateforme permet de livrer les nouvelles versions des libs partagés et créés pour le projet
  (la-sass-vy, with-login, with-query-router, react-loading-infinite-scroller, redux-react-modals, redux-saga-data...)
- créer un compte sur Npmjs afin d'avoir accès à ces librairies en détail