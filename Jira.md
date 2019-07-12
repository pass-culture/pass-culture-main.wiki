## 1- Tout d'abord, comment nous allons cadencer nos travaux :

Nous allons fonctionner sur des cycles (itérations) de développement d'**une semaine** organisés comme suit :

> Les itérations démarrent le vendredi matin et se termine le jeudi soir suivant chaque semaine.  
> Tous les jeudis matin une version de l'application (tout le travail réalisé durant l'itération) est déployé sur l'environnement de Staging  
> Cette version sera testée durant 2 jours (jeudi et vendredi) par Nicolas pour détecter d'éventuels régressions
> Chaque **Lundi matin**, nous déployons cette version sur la **plateforme de Production** (la fameuse **MEP** : **M**ise **E**n **P**roduction)  

L'objectif est d'avoir une cadence de production régulière et de pouvoir donner de la visibilité sur la suite des travaux et leur planification. Dans l'agenda **PC - Team**  ont été ajoutées les dates des itérations ainsi que les dates de mise en production.

## 2- Ensuite, voici notre nouveau flux de travail :


![flux de travail pass Culture](https://i.imgur.com/QEDuB19.png)

Quelques explications :
Nous allons travailler à travers 3 phases : le cadrage des sujets (les étapes grises), la réalisation (les étapes bleues) et la validation (les étapes vertes)


Tous les tickets créés commencent à l'état de Draft, n'importe qui peut créer des tickets. Ils seront ensuite priorisés et planifiés par Romain et moi même.

### Les étapes grises :
- **Cadrage** : Un ticket passe dans cet état lorsque nous commençons à le découper / détailler, travail surtout de mon côté en collaboration avec Ion, Romain, l'équipe Dev si besoin et bien sur, vous, selon les sujets abordés.
- **Relecture** : Ne maîtrisant pas encore totalement le périmètre fonctionnel, je passerai pendant un temps par une relecture quasi systématiques des sujets cadrés par des "sachants" 
- **Tres amigos** : Il s'agit d'une étape de présentation des tickets à l'équipe sous forme d'atelier en petit comité pour éviter de trop déranger l'équipe dans sa totalité. Les "tres amigos" sont 1 PO, 1 Dev, 1 UX (si pertinent), ils échangent sur le ticket pour vérifier que tout est clair et que tout le monde est aligné sur l'objectif, ils complètent le ticket si besoin. Romain et certain·e·s d'entre vous pourront participer à cet atelier selon les sujets.
- **To Do** : Tickets priorisés prêts à être pris en charge par l'équipe de Dev.

### Les étapes bleues :
- **En cours** : Ticket en cours de réalisation côté Dev
- **Code review** : Relecture du code par un pair, prise en compte des retours et corrections
- **Revue PO** : Etape durant laquelle je vérifie que ce qui a été réalisé correspond bien à ce qui est attendu, je m'occupe de tester les cas passants et non passants pour limiter les mauvaises surprises. Si un défaut est détecté, je suis les correctifs à apporter avec un membre de l'équipe de Dev
- **Revue Graphique** : Si le ticket passe la revue PO, il est alors revu par Ion qui vérifie l'alignement des maquettes et que les comportements correspondent bien à ce qui est était attendu. J'aurai fait le gros du travail en amont mais Ion à un oeil que je ne possède pas sur le sujet. Bien sur seuls les tickets impactant l'IHM passeront pas cette étape
- **Revue Biz Dev** : Il s'agira d'une étape surtout utilisée dans le cas de ticket que vous auriez remonté vous même (bug, évolution ...) afin de vérifier que le résultat correspond bien à vos attentes. Là aussi, seuls les tickets "pertinents" passeront pas cette étapes.

### Les étapes vertes :
- **Ready for Release** : Tickets considérés comme terminés en terme de développement et pouvant être déployés en production
- **Revue Globale** : Avant chaque mise en production, une passe globale sur les applicatifs sera réalisé sur staging pour vérifier qu'il n'y a pas d'effet de bord / régression sur l'application
- **PROD** : Tickets déployés sur la plateforme de production


## 3- Passons à JIRA à proprement parlé : le Dashboard

JIRA est à l'origine un outils de ticketing / suivit de bug. Il a évolué avec le temps pour permettre de piloter des projets de développements logiciels.
Voici l'écran sur lequel vous allez arrivé en vous connectant, votre Dashboard :

![Dashboard Jira](https://i.imgur.com/vecAPyW.png)


3 éléments principaux :

**1** : la liste des tickets que vous avez créé ainsi que leur état d'avancement et l'itération dans lequel ils sont planifiés. Vous pouvez cliquer sur le numéro du ticket pour accéder aux détails.   
**2** : la liste des tickets qui vous sont affectés, soit vous êtes entrain de travailler dessus, soit quelqu'un vous l'a affecté pour demander votre aide. Dans ce dernier cas, vous aurez reçu une notification par email.   
**3** : C'est par là que vous pouvez créer de nouveaux tickets, voir ci-dessous   

## 4- Création de ticket


Au clique sur le "+", vous aurez une interface de saisie comme celle-ci : 

![Ajout de ticket Jira](https://i.imgur.com/hEbDOfa.png)

Voici la liste des champs à renseigner :

**Issue Type** : C'est le type de ticket que vous voulez créé. Dans un premier temps ce sera surtout des bugs et des idées.

![Issue Type Jira](https://i.imgur.com/197ETWZ.png)

- **Tech Task** : Ce sont les tâches techniques, elles n'apportent pas de valeur fonctionnelle immédiates mais elles sont indispensable au bon fonctionnement de l'application
- **Story** : Les user story, ce sont les tickets fonctionnels, ceux qui apportent de la valeur métier, le gros de nos tickets donc.
- **Bug** : Ca parle de soit même, les comportements anormales des applications
- **Epic** : Ce sont des grosses fonctionnalités que nous découpons ensuite en user story, cela nous permet de suivre l'avancement des fonctionnalités complexes (exemples : la - recherche, la page compta ...) J'ai prévu de les présenter à terme sous la forme de road map
- **Idée** : Histoire que toutes vos bonnes idées pour le futur de notre produit ne se perde pas j'ai créé ce type de ticket, si vous avez une idée, même vague, même lointaine, - n'hésitez pas à l'y enregistrer ! Nous passerons en revue ces tickets régulièrement (modalité encore à imaginer)
- **OPS Task** : Ce sont les tâches d'infrastructure
- **Design Task** : Ce sont des tâches réalisés par Ion qui concernent le design et l'UX de l'application, ce sont généralement des travaux assez en amont dont nous discutons ensemble avant de passer à la réalisation

**Summary** : Le titre du ticket, tout simplement

**Description** : Pour les bugs, merci de toujours renseigner a minima ces informations pour nous aider à mieux traiter les problèmes :
- Environnement concerné (Prod, Intégration ...)
- Description du comportement problématique constaté 
- Capture d'écran si cela vous semble pertinent pour bien comprendre le problème
- Conditions de reproduction (quelles donnée utilisées, quels actions réalisés pour reproduire le cas etc...)
- Comportement attendu : pour bien comprendre la correction demandée

---
[[Bonnes Pratiques|home-good-practice]]
[[Home|home]]