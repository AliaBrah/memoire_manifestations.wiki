Cette page a comme but de détailler les étapes de nettoyage des données et de la création de la visualisation de données utilisée pour notre analyse.

# Nettoyage des données
Le nettoyage des données s'est fait grâce à l'importation des données dans une [nouvelle base](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/Base_donnees/base_75_2011.db), afin de pouvoir les travailler et les nettoyer grâce à des requêtes SQL sur DBeaver.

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
Ensuite, nous avons utilisé cette View pour en créer une autre qui regroupe le nombre de même occurrences des modalités des formes que prend la contestation politique par année.
### Requête SQL pour créer la View "evenement_75_2011"
    CREATE VIEW evenement_75_2011
    AS
    SELECT 
     fe.year,
     fe.form ,
     COUNT(*) AS event_count -- Nombre d'événements pour chaque combinaison
    FROM 
     filtred_event fe  -- Utilisez la table créée précédemment ou votre table d'origine
    GROUP BY 
     fe.year,
     fe.form 
    ORDER BY 
     fe.year, 
     fe.form;

Cette View a été exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/CSV/analyse_75_2011_forme.csv) qui sera utilisé pour effectuer la première visualisation de données.

## Selection des modalités
Ensuite, nous avons sélectionné les formes d'évènements de protestations qui sont intéressantes pour notre analyse. C'est pourquoi nous avons choisi parmi les 35 modalités de la variable "form", celles qui concernent les évènements sur la voie publique et les meetings. Voici les modalités sélectionnées:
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

## Filtrer les données et création d'une View reprenant les modalités sélectionnées
Nous avons créer grâce à la sélection de ces modalités et la View précédente une nouvelle qui reprend les modalités et leur "goal_recode", c'est-à-dire le thème ou la cause qui a motivé l'évènement de contestation politique.
### Requête SQL pour créer la View "view_goal_75_2011"
    CREATE VIEW view_goal_75_2011
    AS   
    SELECT 
     fe.year,
     fe.form ,
     fe.goal_recode 
    FROM 
     filtred_event fe  -- Utilisez la table créée précédemment
    WHEre
     fe.form IN ('demonstration, protest march', 'illegal demonstration', 'other demonstrative forms', 'protest meeting','demonstration with violence','other symbolic/ludic non-confrontational forms', 'symbolic/ludic confrontational actions', 'other legal confrontational forms', 'other illegal confrontational forms', 'other illegal and violent confrontational forms');
Finalement, nous avons utilisé cette View pour en créer une autre qui regroupe le nombre de d'évènement de contestation politique avec le même thème par année.

### Requête SQL pour créer la View "themes_75_2011"
    CREATE VIEW themes_75_2011
    AS    
    SELECT 
     vg.year,
     vg.goal_recode ,
     COUNT(*) AS event_count -- Nombre d'événements pour chaque combinaison
    FROM 
     view_goal_75_2011 vg  -- Utilisez la table créée précédemment ou votre table d'origine
    GROUP BY 
     vg.year,
     vg.goal_recode 
    ORDER BY 
     vg.year, 
     vg.goal_recode;
Cette View a été exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/CSV/analyse_75_2011_theme.csv) qui sera utilisé pour effectuer la seconde visualisation de données.

# Visualisation des données
Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/Python/analyse_75_2011.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création graphique linéaire

Ce graphique linéaire à pour but de visualiser l'évolution entre 1979 et 2000 du nombre d'évènements de contestation politique. Nous avons décidé de commencer la visualisation en 1979, comme nous avons déjà effectué une visualisation de données jusqu'en 1978 grâce à une autre base de données. Nous avons choisi de circonscrire ce graphique jusqu'en 2000, afin que la visualisation de données couvre la deuxième moitié du XXe siècle. Nous avons repris la même sélection des modalités de forme de contestation que ci-dessus.
### Script python
    import pandas as pd
    import matplotlib.pyplot as plt
    import seaborn as sns
    df = pd.read_csv('analyse_75_2011_forme.csv')
    # Filtrer les années entre 1975 et 2011 inclus
    filtered_df = df[(df['year'] >= 1979) & (df['year'] <= 2000)]

    # Groupes d'intérêt pour fk_forme
    group1 = ['demonstration, protest march', 'illegal demonstration', 'other demonstrative forms', 'protest meeting','demonstration with violence','other symbolic/ludic non-confrontational forms', 'symbolic/ludic confrontational actions', 'other legal confrontational forms', 'other illegal confrontational forms', 'other illegal and violent confrontational forms']

    # Créer des agrégations pour chaque groupe
    summary = filtered_df.groupby('year').apply(lambda x: pd.Series({
        'Evenements': x.loc[x['form'].isin(group1), 'event_count'].sum()
    
    })).reset_index()


    # Créer le graphique
    plt.figure(figsize=(10, 6))  # Taille du graphique

    # Tracer  une courbe
    plt.plot(summary['year'], summary['Evenements'], label='Evènements sur la voie publique et meetings', marker='s')

    # Ajouter des légendes et des titres
    plt.xlabel("Année")
    plt.ylabel("Nombre d'événements")
    plt.title("Nombre d'événements de contestation politique en Suisse de 1979 à 2000")
    plt.legend()

    # Afficher la grille
    plt.grid(True)
    plt.show()

### Résultat du code
![graphique linéaire 1979 à 2000](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/Visualisation/distribution_evenements_79_2000.png)

## Fig 2 : Graphique linéaire des thèmes
Ce graphique linéaire a comme but de montrer les différentes causes et thèmes qui ont motivés les évènements de contestation de la figure 1.
### Selection des modalités et catégorisation
La variable "goal_recode" est composée de 22 modalités, nous avons décidé de les regrouper en 4 catégories: 
1. **Nouveaux mouvement sociaux (NMS)**: cette catégorie regroupe les luttes pour l'environnement, la solidarité interne aux étrangers ou l'antiracisme, les luttes féministes et les luttes LGBTQIA+, le mouvement des autonomes. Elle est s'appuie sur la définition donnée par Didier Chabanet dans _le Dictionnaire des mouvements sociaux_. Il définit ces derniers comme les luttes qui ont pris de l'importance à partir des années 60 et dans le sillage de Mai 68 et qui se développent en dehors de la sphère industrielle.
* Modalités qui composent la catégorie: Anti-Nuclear Energy, Environment,  Homosexuals, Solidarity internal (incl. anti-racism), Foreigners internal, Women, Other left, Squatters, autonomous youth.
2. **Les mouvements pour les droits humains et la solidarité internationale**: Même si cela peut être catégorisé dans les NMS, nous voulons faire une catégorie pour la lutte pour les droits civiles, la paix, la solidarité internationale. C'est-à-dire, ce qui se passe en dehors de la Suisse.
* Modalités qui composent la catégorie: Civil rights, Foreigners external, Peace, Solidarity external, Other right, Internat. cooperation (incl. EU), Global justice mobilization.
3. **Lutte ouvrière**: nous avons mis dans cette catégorie en plus des ouvriers, les manifestations organisées par les agriculteurs, comme ils sont des travailleurs.
* Modalités qui composent la catégorie: Labor, Farmers.
4. **Les autres thèmes**: cette catégorie regroupe toutes les manifestations qui concernent les mobilisations régionales ou de droite.
* Modalités qui composent la catégorie: Others, Countermobilization NSM, Other left, Regionalist mobilization, Right-wing extremism, Squatters, autonomous youth, Education.

### Script python
    df = pd.read_csv('analyse_75_2011_theme.csv')
    # Filtrer les années entre 1975 et 2011 inclus
    filtered_df = df[(df['year'] >= 1979) & (df['year'] <= 2000)]

    # Groupes d'intérêt pour fk_forme
    group1 = ['Anti-Nuclear Energy', 'Environment', 'Homosexuals', 'Solidarity internal (incl. anti-racism)', 'Foreigners internal', 'Women', 'Other left', 'Squatters, autonomous youth']
    group2 = ['Civil rights', 'Foreigners external', 'Peace', 'Solidarity external', 'Other right', 'Internat. cooperation (incl. EU)', 'Global justice mobilization']
    group3 = ['Labor', 'Farmers']
    group4 = ['Others', 'Countermobilization NSM', 'Regionalist mobilization', 'Right-wing extremism', 'Education']
    # Créer des agrégations pour chaque groupe
    summary = filtered_df.groupby('year').apply(
        lambda group: pd.Series({
            'NMS': group.loc[group['goal_recode'].isin(group1), 'event_count'].sum(),
            'Sol_internationale': group.loc[group['goal_recode'].isin(group2), 'event_count'].sum(),
            'Lutte_ouvriere': group.loc[group['goal_recode'].isin(group3), 'event_count'].sum(),
            'Autres': group.loc[group['goal_recode'].isin(group4), 'event_count'].sum(),
        })
    ).reset_index()


    # Créer le graphique
    plt.figure(figsize=(10, 6))  # Taille du graphique

    # Tracer  une courbe
    plt.plot(summary['year'], summary['NMS'], label='NMS', marker='s')
    plt.plot(summary['year'], summary['Sol_internationale'], label='Solidarité internationale', marker='o')
    plt.plot(summary['year'], summary['Lutte_ouvriere'], label='Lutte ouvrière', marker='^')
    plt.plot(summary['year'], summary['Autres'], label='Autres', marker='v')


    # Ajouter des légendes et des titres
    plt.xlabel("Année")
    plt.ylabel("Nombre d'événements")
    plt.title("Thèmes des événements de contestation politique en Suisse de 1979 à 2000")
    plt.legend()

    # Afficher la grille
    plt.grid(True)
    plt.show()
### Résultat du code
![graphique linéaire thèmes 1979 à 2000](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/Visualisation/themes_evenements_79_2000.png)
