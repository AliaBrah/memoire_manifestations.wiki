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


## Fig 2 : graphique linéaire qui démontre les différents thèmes, cause du graphique précédent

22 modalité dans la "goal_recode", nous avons décidé de les regrouper en 4 catégories: 
1. **Nouveaux mouvement sociaux (NMS)**: cette catégorie regroupe les luttes pour l'environnement, la solidarité interne aux étrangers ou l'antiracisme, les luttes féministes et les luttes LGBTQIA+, le mouvement des autonomes. Elle est s'appuie sur la définition donnée par Didier Chabanet dans _le Dictionnaire des mouvements sociaux_. Il définit ces derniers comme les luttes qui ont pris de l'importance à partir des années 60 et dans le sillage de Mai 68 et qui se développent en dehors de la sphère industrielle.
* Modalités qui composent la catégorie: Anti-Nuclear Energy, Environment,  Homosexuals, Solidarity internal (incl. anti-racism), Foreigners internal, Women, Other left, Squatters, autonomous youth.
2. **Les mouvements pour les droits humains et la solidarité internationale**: Même si cela peut être catégorisé dans les NMS, nous voulons faire une catégorie pour la lutte pour les droits civiles, la paix, la solidarité internationale. C'est-à-dire, ce qui se passe en dehors de la Suisse.
* Modalités qui composent la catégorie: Civil rights, Foreigners external, Peace, Solidarity external, Other right, Internat. cooperation (incl. EU), Global justice mobilization.
3. **Lutte ouvrière**: nous avons mis dans cette catégorie en plus des ouvriers, les manifestations organisées par les agriculteurs, comme ils sont des travailleurs.
* Modalités qui composent la catégorie: Labor, Farmers.
4. **Les autres thèmes**: cette catégorie regroupe toutes les manifestations qui concernent les mobilisations régionales ou de droite.
* Modalités qui composent la catégorie: Others, Countermobilization NSM, Other left, Regionalist mobilization, Right-wing extremism, Squatters, autonomous youth, Education.