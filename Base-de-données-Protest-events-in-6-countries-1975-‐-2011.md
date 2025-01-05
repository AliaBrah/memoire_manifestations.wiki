Cette page a comme but de détailler les étapes de nettoyage des données et de la création de la visualisation de données utilisée pour notre analyse.
Les données de base se trouvent dans ce [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/Data_base_donnee/CSV/poldem-protest_6.csv)

# Nettoyage des données
Le nettoyage des données s'est fait grâce à l'importation des données dans une [nouvelle base], afin de pouvoir les travailler et les nettoyer grâce à des requêtes SQL sur DBeaver.

## Création d'une première View des évènements qui se déroulent en Suisse
Nous avons commencé par créer une View qui regroupe seulement les évènements concernant la Suisse.
### Requête SQL pour créer la View "filtred_event"
  
    SELECT -- sélection des variables qui nous intéressent
     i.country,
     i.year,
     i.form,
     i.form_recode,
     i.goal_recode
    FROM 
     import_75_2011 i 
    WHERE 
     country = 'CH';

## Selection des modalités
Ensuite, nous avons sélectionné les formes d'évènements de protestations qui sont intéressantes pour notre analyse. C'est pourquoi nous avons choisi parmi les 35 modalités de la variable "form", celles qui concernent les évènements sur la voie publique et les meetings, comme nous les considérons comme faisant partie des cycle de protestations. Voici les modalités sélectionnées:
* demonstration, protest march
* protest meeting
* illegal demonstration
* demonstration with violence
* other symbolic/ludic non-confrontational forms
* symbolic/ludic confrontational actions
* other legal confrontational forms
* other demonstrative forms
* other illegal confrontational forms
* other illegal and violent confrontational forms

Nous pouvons souligner que cette base de données ne recense pas les grèves contrairement à la base de données que nous utilisions pour la période entre 1945 et 1978.

## Filtrer les données et création d'une deuxième View
Après avoir sélectionné les modalités qui nous intéressent nous avons créé une table en filtrant la View "filtred_event". Voici la requête SQL pour 

# Visualisation des données
Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver ici. Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.