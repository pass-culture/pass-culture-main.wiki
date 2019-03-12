## Script PC

(copié / collé du readme main)   
`pc` c'est la commande à connaître pour bosser sur le pass Culture


Pour lancer l'instalation:
```bash
pc install
```
Le script `pc` sera automatiquement lié dans votre dossier `/usr/local/bin`

### Init
Pour verifier les tests:
```bash
pc test-backend
```

Pour avoir une database de jeu:
```bash
pc sandbox -n industrial
```

### Démarrage

Pour lancer l'API:
```bash
pc start-backend
```

Pour lancer l'appli Web:
```bash
pc start-webapp
```

Pour lancer le portail pro:
```bash
pc start-pro
```


## Développeurs.ses

### Rebuild

Pour reconstruire l'image docker sans cache
```bash
pc rebuild-backend
```

### Restart

Pour effacer la base de données complétement, et relancer tous les containers:
```bash
pc restart-backend
```

### Reset

Si vos serveurs de dev tournent, et que vous souhaitez juste effacer les tables de la db:
```bash
pc reset-sandbox-db
```

Si vous voulez juste enlever les recommandations et bookings crées en dev par votre navigation:
```bash
pc reset-reco-db
```


### Migrate

Vous pouvez passer toutes les cli classiques d'alembic comme ceci:
```bash
pc alembic upgrade
```

### Test

Pour tester les apis du backend:
```bash
pc test-backend
```

Pour tester les apis du frontend:
```bash
pc test-frontend
```

Pour tester la navigation du site web
```bash
pc -e production test-cafe-webapp -b firefox
```

Exemple d'une commande test en dev sur chrome pour un fichier test particulier:
```bash
pc test-cafe-pro -b chrome:headless -f signup.js
```

### Restore DB

Pour restorer un fichier de dump postgresql (file.pgdump) en local:

```bash
pc restore-db file.pgdump
```