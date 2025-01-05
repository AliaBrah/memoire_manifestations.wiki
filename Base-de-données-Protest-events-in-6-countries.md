Cette page a comme but de détailler les étapes de nettoyage des données et de la création de la visualisation de données utilisée pour notre analyse.
Les données de base se trouvent dans ce [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/Data_base_donnee/CSV/poldem-protest_6.csv)

# Nettoyage des données
Le nettoyage des données s'est fait grâce à l'importation des données dans une [nouvelle base], afin de pouvoir les travailler et les nettoyer grâce à des requêtes SQL sur DBeaver.

Nous avons commencé par créer une View qui regroupe seulement les évènements concernant la Suisse. Voici la requête SQL pour créer cette View "filtred_event":
   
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

# Visualisation des données
Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver ici. Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.