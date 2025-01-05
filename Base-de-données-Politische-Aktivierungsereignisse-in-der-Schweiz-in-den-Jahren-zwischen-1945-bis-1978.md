Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour notre analyse.

# Nettoyage des données
Le nettoyage des données s'est fait grâce à l'importation des données dans une [nouvelle base](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_45_78/Base_donnees/base_45_78.db), afin de pouvoir les travailler et les nettoyer grâce à des requêtes SQL sur DBeaver.

## Selection des modalités
Comme la base de données possède une grande quantité d'informations, notamment 394 variables, nous nous sommes intéressés à la forme qu'ont pris les diverses activités politiques. La variable "form1" possède 92 modalités. Nous en avons sélectionnées 8. Ces dernières sont les suivantes:

* clé primaire de la forme : 21, nom de la forme: Démonstration publique (autorisée)
* clé primaire de la forme : 22, nom de la forme: Démonstration publique (non-autorisée)
* clé primaire de la forme : 23, nom de la forme: Démonstration publique (aucune info sur l'autorisation)
* clé primaire de la forme : 24, nom de la forme: Manifestation de rue
* clé primaire de la forme : 25, nom de la forme: Meeting
* clé primaire de la forme : 32, nom de la forme: Grève classique (plus d'un jour et travailleurs contre patronat)
* clé primaire de la forme : 33, nom de la forme: Grève classique (moins d'un jour)
* clé primaire de la forme : 50, nom de la forme: Sit-in

Ces modalités reprennent exactement celle de la base de données, les noms des formes d'actions ont juste été traduite de l'allemand au français.

Nous avons décidé de choisir ces modalités, car les évènements sur la voie publique répondent à la même catégorie que les évènements composants l'objet principal de la recherche. Nous avons aussi sélectionné les grèves, comme notre analyse concerne l'histoire ouvrière et est particulièrement liée aux vagues de grèves. De plus, nous avons décidé de prendre le Sit-in, comme c'est une action qui se déroule dans l'espace public.

## Création d'une nouvelle table de correspondance et nettoyage
Après avoir sélectionné les modalités qui nous intéressent nous avons créé une table avec celles-ci, que nous avons lié à la table de la base de données principale. grâce à cela, nous avons créé une View qui regroupe d'occurrences des modalités sélectionnés par année et qui calcul le pourcentage de la proportion d'un type d'évènements lors d'une année. Cette dernière variable n'a pour finir pas été utilisée lors de la phase de visualisation.
### Requête SQL pour créer la View "analyse_distribution_eve"

    -- analyse_distribution_eve source

    CREATE VIEW analyse_distribution_eve
    AS
    WITH total_evenements AS (
     SELECT
        i.ajahr,                  -- On utilise ici i.ajahr pour l'année
        COUNT(*) AS total
     FROM
        Import_45_78 i 
     GROUP BY
        i.ajahr
    )
    SELECT
     i.ajahr,                                      -- Année
     t.fk_forme ,
     t.nom_forme_action,                           -- Type d'événement (nom_forme_action)
     COUNT(*) AS nombre_evenements,                 -- Nombre d'événements par type et année
     ROUND(COUNT(*) * 100.0 / te.total, 2) AS pourcentage_evenements  -- Calcul du pourcentage
    FROM
     Import_45_78 i
    JOIN
     table_forme_action t ON i.form1 = t.fk_forme  -- Jointure avec table_forme_action pour les types d'événements
    JOIN
     total_evenements te ON i.ajahr = te.ajahr      -- Jointure avec la CTE total_evenements pour obtenir le total des événements par année
    GROUP BY
     i.ajahr, 
     t.nom_forme_action, 
     te.total
    ORDER BY
     i.ajahr, 
     t.nom_forme_action;

Nous avons exporté cette View en [fichiers CSV](https://github.com/AliaBrah/memoire_manifestations/tree/main/analyse_base_45_78/CSV), qui sont utilisés pour créer les deux visualisations ci-dessous.

# Visualisation des données
Le script python qui regroupe les deux visualisations de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_45_78/Python/script_base_45_78.ipynb). Tous les codes python ont été réalisés grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un diagramme à barres
Distribution des évènements regroupés par tranche de 5 ans de 1945 à 1978.
### Script python
    import pandas as pd
    import matplotlib.pyplot as plt
    import seaborn as sns
    df = pd.read_csv('CSV/analyse_distribution_ev.csv')
    # Créer une colonne 'tranche_5_ans' pour regrouper les années par tranches de 5 ans
    df['tranche_5_ans'] = pd.cut(df['ajahr'], bins=range(45, 81, 5), right=False, labels=['1945-1950', '1951-1955', '1956-1960', '1961-1965', '1966-1970', '1971-1975', '1976-1980'])

    # Créer une table pivotée avec les types d'événements en colonnes et les tranches de 5 ans en indices
    df_pivot = df.pivot_table(index='tranche_5_ans', columns='nom_forme_action', values='nombre_evenements', aggfunc='sum', observed=False)

    # Créer un graphique en barres empilées
    ax = df_pivot.plot(kind='bar', stacked=True, figsize=(16, 8), colormap='Set2')

    # Ajouter un titre et des labels
    plt.title('Distribution des événements de contestation politique en Suisse ', fontsize=16)
    plt.xlabel('Tranche de 5 ans', fontsize=12)
    plt.ylabel('Nombre d\'événements', fontsize=12)

    for p in ax.patches:
      height = p.get_height()  # Récupérer la hauteur de chaque segment
      if height >= 10:  # Vérifier si le nombre d'occurrences est au moins 10
        x = p.get_x() + p.get_width() / 2  # Calculer la position x
        y = p.get_y() + height / 2  # Calculer la position y
        ax.text(x, y, str(int(height)), ha='center', va='center', fontsize=10, color='black')

    # Ajouter le total au-dessus de chaque barre
    totals = df_pivot.sum(axis=1)  # Somme des événements par tranche

    for i, total in enumerate(totals):
       # Positionner le texte juste au-dessus de chaque barre
       ax.text(i, total + 2, str(int(total)), ha='center', va='bottom', fontsize=12, fontweight='bold', color='black')
    plt.savefig('distribution_evenements_45_78.png', dpi=300, bbox_inches='tight')

    # Afficher le graphique
    plt.tight_layout()
    plt.show()

### Résultat du code
Cette visualisation de données permet d'inscrire le cycle de manifestations que nous étudions dans une perspective macrohostorique. C'est-à-dire que nous pouvons souligner qu'il y a une vague de contestations lors de la fin de la Seconde Guerre mondiale. Les manifestations de rue et les grèves cessent lors des Trente Glorieuses, période de haute conjoncture. Dès 1970, il y a de nouveau une vague de contestations politiques et donc le cycle de manifestations en solidarité à la grève ouvrière à Besançon fait partie d'une vague plus grande d'évènements.
![Diagramme à barres distributions des évènements par tranche de 5 ans de 1945 à 1978](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_45_78/Visualisation/distribution_evenements_45_78.png)

## Figure 2: Création graphique linéaire
Ce graphique linéaire à pour but de visualiser l'évolution entre 1967 et 1978 le nombre de grèves et d'évènements de contestation politique. Nous avons décidé de prendre cette décennie, pour montrer l'influence de Mai 68 sur les manifestations de rue et le retour des grèves dans l'usine à partir de 1971.

Nous avons regroupé tous les évènements politiques sur la voie publique et les meetings ensemble pour faire une catégorie "évènements de contestation politique". Cette décision de regrouper dans une même catégorie les meetings et les démonstrations publiques répond à la manière dont nous avons analyser le cycle d'évènements en solidarité à la grève des Lip en Suisse. En effet, nous avons considéré les meetings comme des évènements politiques faisant partie du cycle de manifestations.

Les modalités suivantes forment le premier groupe:
* Démonstration publique (aucune info sur l'autorisation)
* Démonstration publique (autorisée)
* Démonstration publique (non-autorisée)
* Manifestation de rue
* Meeting

Nous avons composé le deuxième groupe "Grèves" avec les modalités suivantes:
* Grève classique (moins d'un jour)
* Grève classique (plus d'un jour et travailleurs contre patronat)

### Script python

    import pandas as pd
    import matplotlib.pyplot as plt
    import seaborn as sns
    df = pd.read_csv('CSV/analyse_68_78_manif_greve.csv')
    # Convertir la colonne 'ajahr' en entiers pour éviter les problèmes de filtrage
    df['ajahr'] = df['ajahr'].fillna(0).astype(int)

    # Filtrer les années entre 67 et 78 inclus
    filtered_df = df[(df['ajahr'] >= 67) & (df['ajahr'] <= 78)]

    # Groupes d'intérêt pour fk_forme
    group1 = [21, 22, 23, 24, 25]
    group2 = [32, 33]

    # Créer des agrégations pour chaque groupe
    summary = filtered_df.groupby('ajahr').apply(lambda x: pd.Series({
    'Evenements_contestation_politique': x.loc[x['fk_forme'].isin(group1), 'nombre_evenements'].sum(),
    'Greves': x.loc[x['fk_forme'].isin(group2), 'nombre_evenements'].sum()
    })).reset_index()

    # Créer le graphique
    plt.figure(figsize=(10, 6))  # Taille du graphique

    # Tracer les deux courbes
    plt.plot(summary['ajahr'], summary['Greves'], label='Grèves', marker='o')
    plt.plot(summary['ajahr'], summary['Evenements_contestation_politique'], label='Evènements sur la voie publique', marker='s')
 
    # Ajouter des légendes et des titres
    plt.xlabel("Année")
    plt.ylabel("Nombre d'événements")
    plt.title("Nombre d'événements de contestation politique et de grèves en Suisse de 1967 à 1978")
    plt.legend()

    # Afficher la grille
    plt.grid(True)
    plt.show()

### Résultat du code
![graphique linéaire](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_45_78/Visualisation/distribution_evenements_67_78.png)
