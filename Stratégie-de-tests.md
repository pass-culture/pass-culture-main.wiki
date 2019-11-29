# La revue de code (code review)

## Pourquoi les tests ?

- Ils documentent ce que fait le code
- Ils permettent de vérifier la non régression,
- Ils permettent de refacto
- C’est le contrat du dev

Quelques règles :

## Quels tests faire ?

Au minimum, des tests d’intégration
Tester la disponibilités des ressources annexes (ex: les tests Tite Live peuvent bloquer l’intégration)
Si on a un problème à isoler une fonction pour la tester, on demande

## Nommer les tests 
> Ce qui est utile, c’est un test qui ne passe pas, et quand il ne passe pas on veut savoir directement ce qui ne passe pas
- Le nom du test doit permettre de savoir ce qu’on teste  
- un non-dev doit être capable de lire et comprendre le rapport  

Par exemple, pour la force d’un mot de passe :  
Bad : `should_respect_regex`  
Good: `should_contain_capital_letter`


## Un formalisme : Given / When / Then

Tous les tests du pass Culture respecte ce formalisme :

- given : de l'initialisation de données
- when : une seule ligne (une action, un appel de fonction, un fire d'event, etc. ; c'est ce qui est testé)
- then : seulement des assertions


## Test des fichiers composés


Ex pour `Search.js`  
:heavy_check_mark: Faire :
`Export classSearch extends Component{ }`

:no_entry_sign: et non :  
`export default compose(...) (Search)`

---
[[Bonnes Pratiques|home-good-practice]]
[[Home|home]]