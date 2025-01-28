Cette page a pour but d'expliquer et d'expliciter les différents objets et leurs relations qui sont représentés dans le [modèle conceptuel (MDC)](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/MDC/MDC.drawio) de la base de données. Cette étape est primordiale pour construire une base de données qui fonctionne. De fait, chaque objet et chaque relation entre les objets vont être retranscrits respectivement en tableaux et en liaisons via des clés étrangères.

Dans le MDC ci-dessous, les objets sont ordonnés selon leur typologie, c'est-à-dire que s'ils sont des _persistent item_, ils sont représentés en vert et s'ils sont des _temporal entity_ en rose.
# Modèle conceptuel de la base de données
![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/MDC/MDC.png)

# **Persistent item**
## Cause
Élément pour lequel la manifestation a été organisée et ou qui déclenche la manifestation.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition._ 
## Moyen d'action
Moyen utilisé pour exprimer la revendication (slogan, pancarte, destruction de matériel,...)
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition._
## Personne
Les individus de l'espèce humaine.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, prénom, genre_.
## Organisation ou association politique
Un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Rôle
La fonction remplie par quelqu'un dans une organisation ou association politique.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Lieu
Portion déterminée de l'espace
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, ville, NPA, rue, latitude, longitude_.
## Source
Désigne la source qui donne l'information sur la manifestation. Cette objet sera lié à presque toutes les tables, ce que nous n'avons pas pu représenté sur le MDC pour des raisons de lisibilité. 
### Propriétés
Les propriétés de cet objet sont les suivantes: _cote, auteur-ice, titre, pagination, date, type, institution, url_.


# **Temporal entity**
Ces objets ont comme propriété de marquer une relation dans le temps.
## Évènement
Désigne par une désignation générale les différents type de manifestations qui vont être analysées lors de cette recherche.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, date, heure_debut, heure_fin, nombre_personnes, type, statut_legal_.
## Participation
Cette _temporal entity_ a comme but de lier les évènements et les personnes, afin de faciliter cette relation dans la base de données. C'est pour cela qu'elle ne possède aucune propriété.
## Membre
Cette _temporal entity_ a comme but de lier les organisations et les personnes, afin de faciliter cette relation dans la base de données. C'est pour cela qu'elle ne possède aucune propriété.