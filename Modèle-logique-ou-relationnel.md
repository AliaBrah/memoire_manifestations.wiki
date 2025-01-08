# Conceptualisation explicite de la base de données
Cette page a pour but de conceptualiser explicitement la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) que nous avons créée. Chaque puce indique une table dans la base de données, chaque propriété représente une variable et les relations qu'il y a entre les tables sont les clés étrangère et mise en gras "fk", qui signifie foreign key. Cette conceptualisation est ordonnée selon l'ordre alphabétique, qui est celui dans la base de données.

* cause (_pk_cause_, nom)
* evenement (_pk_evenement_, nom, date, heure_debut, heure_fin, type, nombre_personnes, statut_legal, **fk_lieu_debut**, **fk_lieu_fin**)
* liaison_source_evenement (**fk_source**, **fk_evenement**)
* liaison_cause_evenement (**fk_cause**, **fk_evenement**, **fk_source**)
* liaison_evenement_evenement (**fk_evenement_cible**, **fk_evenement_source**, importance)
* liaison_moyen_evenement (**fk_evenement**, **fk_moyen_action**, **fk_source**)
* liaison_org_organisation_evenement (**fk_organisation**, **fk_evenement**, **fk_source**)
* liaison_pres_organisation_evenement (**fk_organisation**, **fk_evenement**, **fk_source**)
* lieu (_pk_lieu_, nom, ville, NPA, rue, pays, latitude, longitude)
* membre (_pk_membre_, **fk_rôle**, **fk_organisation**, **fk_personne**, **fk_source**)
* moyen_action (_pk_moyen_action_, nom, definition)
* organisation_association (_pk_organisation_, nom, definition)
* participation (_pk_participation_, **fk_evenement**, **fk_personne**, **fk_source**)
* personne (_pk_personne_, prenom, nom, genre)
* role (_pk_role_, nom)
* source (_pk_source_, cote, auteur_ice, titre, pagination, date, type, institution, url)

## Commentaires
Toutes les tables "liaison" représentent une relation de "n" à "n" dans le MDC. Ces tables sont nécessaires comme "n" objets peuvent être en relation avec "n" autres objets. Par exemple il y a plusieurs moyens d'action qui peuvent être utilisés lors de différents évènements.

Tous les accents des mots ont été retirés, afin de permettre le bon fonctionnement de la base de données.