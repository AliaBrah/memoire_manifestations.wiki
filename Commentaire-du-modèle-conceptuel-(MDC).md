Cette page a pour but d'expliquer et d'expliciter les différents objets et leurs relations qui sont représentés dans le [modèle conceptuel (MDC)](https://github.com/AliaBrah/memoire_manifestations/blob/main/MDC/MDC.drawio). Les objets sont ordonnés selon leur typologie, c'est à dire si ce sont des _persistent item_, en vert dans le fichier ou des _temporal entity_ en rose dans le fichier.
# **Persistent item**
## Manifestation
Rassemblement, défilé de personnes, organisé, en un lieu donné, sur la voie publique, ayant un caractère revendicatif ou symbolique.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, date, nombre de personne_.
## Type de manifestation
Détermine la typologie de la manifestation (meeting, manifestation de rue).
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Cause
Élément pour lequel la manifestation a été organisée et ou qui déclenche la manifestation.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Moyen d'action
Moyen utilisé pour exprimer la revendication (slogan, pancarte, destruction de matériel,...)
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Type de moyen d'action
Détermine la typologie de l'action (violente, non-violente).
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Personne
Les individus de l'espèce humaine.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, prénom, genre_.
## Métier
Une profession caractérisée par une spécificité exigeant un apprentissage, de l'expérience.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, définition_.
## Organisation ou association politique
Un groupe existant indépendamment de l'État, organisé pour poursuivre un but ou un intérêt commun de nature politique, auquel la majorité des membres ont adhéré librement.
### Propriétés
Les propriétés de cet objet sont les suivantes: _nom, année de création, définition_.
## Rôle
La fonction remplie par quelqu'un dans une organisation ou association politique.
### Propriétés
La propriété de cet objet est la suivante: _nom_.
## Lieu
Portion déterminée de l'espace
### Propriétés
Les propriétés de cet objet sont les suivantes: _ville, NPA, rue, latitude, longitude_.
## Source
Désigne la source qui donne l'information sur la manifestation.
### Propriétés
Les propriétés de cet objet sont les suivantes: _cote, titre, date, type_.


# **Temporal entity**
Ces objets ont comme propriété de marquer une relation dans le temps.
## Naissance
Commencement de la vie indépendante pour un être vivant, au sortir de l'organisme maternel.
### Propriétés
Les propriétés de cet objet sont les suivantes: _date_.
## Poursuite
C'est le fait d'avoir exercé tel ou tel métier.
### Propriétés
Les propriétés de cet objet sont les suivantes: _année de début_.
## Déroulement
Ceci désigne le déroulement de la manifestation.
### Propriétés
Les propriétés de cet objet sont les suivantes: _heure de début, heure de fin_.
## Membre
C'est le fait d'être membre de telle organisation ou association politique lors d'une durée déterminée.
### Propriétés
Les propriétés de cet objet sont les suivantes: _année de début, année de fin_.