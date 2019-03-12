# Nommer les choses 

## En général

On a fait le choix d'être explicite sur le pass et de nommer les choses sans acronymes avec leur vrai nom.
Ca n'est jamais facile de bien nommer les choses donc on peut demander leur avis aux autres


## Noms de fonction : 

Nommer les fonctions :
2 règles :

*Commence par un verbe*
Le nom me permet de comprendre ce que fait la fonction

Indiquer le type des arguments et de ce que retourne la fonction :
Exemple (Python) 

`Def my_func(arg1: str) -> int:`

## camelCase ou snake_case ?

### c'est quoi ?

Le camelCase et le snake_case sont deux conventions de nommage en informatique : un ensemble de règles pour écrire des noms de variables de fonctions, ou de quoi que ce soit.

* calmelCase : le premier nom en minuscule, tous ceux qui suivent avec une majuscule
`commeCelaOnEcritDesChosesEnCamelCase`  
* snake_case : les noms sont séparés par un _ (underscore)  
* kebab-case : les noms sont séparés par un trait d'union (tiret du 6 sur PC, touche spécifique à gauche du backspace sur Mac)

### sur le pass Culture ?

* camelCase :
Postgresql : Nom de colonnes
@property

* CamelCase
Class Python [ex UserOfferer]

* snake_case : 
Postgresql :  nom_des_tables
Python, le reste


## Nom des tests

Ce qui est utile, c’est un test qui ne passe pas, et quand il ne passe pas on veut savoir directement ce qui passe pas : son nom doit être clair !
* Le nom du test doit permettre de savoir ce qu’on teste
* Un non-dev doit être capable de lire et comprendre le rapport

Par exemple, pour la force d’un mot de passe :
Bad : `should_respect_regex`
Good: `should_contain_capital_letter`


## Nom sur Git
### Nom de la branche :

Mettre le numéro du ticket Jira dans le nom de la branche, en minuscule (pour qu'on puisse les retrouver simplement)

`pc-<n°ticket> + .... branche minuscule`

[Renommer une branche](https://www.w3docs.com/snippets/git/how-to-rename-git-local-and-remote-branches.html)

### Nom de commit

Mettre le numéro du ticket Jira dans le message du commit

`PC-<n°ticket> + mon message de commit `

---

[[Bonnes Pratiques|home-good-practice]]
[[Home|home]]


