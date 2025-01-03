Cette page a comme but de détaillé les étapes de nettoyage des données et de la création des visualisations de données utilisées pour notre analyse.

# Nettoyage des données

# Visualisation des données
Le script python qui regroupe les deux visualisations de données produites pour le travail de Master est à retrouvé ici. Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un diagramme à barres
Distribution des évènements regroupés par tranche de 5 ans de 1945 à 1978.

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

### résultat du code
