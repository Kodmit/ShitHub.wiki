# Introduction

L'objectif de cette initiative est de permettre de faire un lien automatiser entre un google sheet de Product Owner (PO) et le board github project (beta) de l'équipe technique afin de permettre une meilleure productivité et communication entre l'équipe technique, l'équipe PO et l'administration.

## Google sheet
Chaque issus crée aura pour objectif de décrire au mieux une spécification fonctionnelle du produit et contient un nombre de d'items à remplir. 

Le contenue de ces items sera directement "aspirer" à partir du google sheet PO et ne devras l'être qu'une fois pour ne pas créer de doublons.

Le traitement devra soit être : 
* Automatique : Chaque nouvelle ligne terminé, est upload et convertie en issus sur le github project.
* Manuelle : Chaque nouvelle ligne terminé est valider manuellement par une ou plusieurs personnes puis upload sur le github project.

## Github Project
Chaque issus crée par le google sheet arrivera directement dans une vue determiné du board project : [nom de la vue].

Cette vue présentera uniquement les issus produit par le google sheet du PO.


# Wireframe

[!]()

# Informations disponibles

## Google sheet

Les colonnes du sheet sont les suivantes : 
* Titre : C'est le titre principal de la spécification décrite. Il doit être parlant et résumé la fonctionnalité
* Objectif détaillé : C'est la description de la fonctionnalité. On y retrouve le POURQUOI, le COMMENT, le QUI, le QUOI, et le OU
* Fonctionnement attendu : Se sont les spécifications fonctionnelle du produit. Elle doit être le plus précise possible dans son fonctionnement, ses rêgles d'utilisation métier, le comportement attendu à l'écran, contenir les wordings statique métier attendu, ...
* Priorité : C'est la priorité pour l'implémentation de cette fonctionnalité. Si la priorité est la plus haute c'est qu'il s'agit d'une fonctionnalité très importante pour l'entreprise et qu'elle doit etre prioritaire devant toutes les autres. Si la priorité est la plus basse, elle n'est pas très importante et peux etre remplacé par une autre dans le sprint
* Milestone/Version : C'est le jalon posé et connu de l'équipe technique qui sera choisie pour le rendu de cette fonctionnalité

Les milestones seront récupéré directement sur github project de manière transparente.

## Github project

Les colonnes du board attendu sont les memes que pour que pour le google sheet et doivent etre leurs reflet.
D'autres colonne sont attendu et seront à remplir par l'équipe technique : 
- Informations disponibles
- Actions


# Actions

|action| effet | composant |rôle|note|
|--|--|--|--|--|
| | | | | |
| | | | | |