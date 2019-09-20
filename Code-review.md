# La revue de code (code review)

## C'est quoi ?

Une revue de code c'est lorsque quelqu'un revoit votre code, pour vous demander des éclaircissements, des conseils, vous poser des questions sur votre code.
C'est une étape du processus de développement du pass Culture, la première étape après que vous ayez fini de coder un ticket, celle qui précède la "revue PO".

## Pourquoi une revue de code ?

- Pour s’assurer de la clarté du code
- Pour que le code soit maintenable
- Assurer l’homogénéité du code
- Pour avoir une bonne architecture / découpage / rangement du code

- Pour la montée en compétence, le partage des connaissances
- On peut être débutant et faire une revue de code
- Est-ce que je comprends ton code ? Quel effort ça m’a demandé pour le comprendre ?

- Être sûr que le travail rendu corresponde bien au ticket
- Reste-t-il des bugs ? A ton bien couvert tous les cas ?
- Éviter les erreurs, les oublis


## Quelques règles :

Chaque ticket doit passer par une revue de code avant d’être mergé, par **au moins une personne** ou plus si le “code est compliqué”

Tous les tests doivent passer avant la revue
De nouveaux tests couvrent ce que j’ai codé
Le build sur circle CI est vert

On peut créer de fausses PR à condition de les préfixer WIP (work in progress) > elles ne doivent pas rester plus de 4 jours
Il faut donc se fier au Kanban
La personne assignée au ticket est en charge de le déplacer sur le Kanban

Faire les ajustements nécessaires dans certains cas
Ex : Si migrations, ne pas oublier le fichier de modèle sur Alembic


## La checklist de la code review :

A chaque fois que vous faites une code review (ou que vous allez en soumettre une) vous devriez vérifier ces points :

- [ ] J’ai compris le code ?
- [ ] J'ai testé les cas limites et les cas généraux
- [ ] Les standards de nommage sont-ils respectés ?
- [ ] Pas de bugs
- [ ] Pas de print / console.log ; commentaires inutiles, un saut de ligne à la fin des fichiers, …
- [ ] J'ai posé des questions


## Encore une question !

> S'il y a des commentaires du genre `# TODO : code something new...` ?
Il faut les transformer en ticket !

> Il y a une longueur maximale ?
En théorie non, mais à partir de 3 jours de devs sur le même ticket, il est sans doute opportun de le séparer en plusieurs sous-tickets


---
[[Bonnes Pratiques|home-good-practice]]
[[Home|home]]