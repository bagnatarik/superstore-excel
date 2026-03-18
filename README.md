# Analyse des ventes : Superstore Dataset

**Note :** Avant l'ouverture du fichier excel `superstore-data-analysis.xlsx`, il est conseillé de télécharger et mettre le dataset dans le même dossier que le fichier d'analyse et sous le nom `Sample - Superstore.csv`.

## Contexte

Analyse exploratoire des ventes d'un e-commerce américain à partir du Superstore Dataset.

**Jeu de données :** [Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)  
**Outils utilisés :** Excel (Power Query, Tableaux croisés dynamiques, Dashboard interactif)

---

## Nettoyage des données

- 9 994 lignes · 21 colonnes · Aucun doublon détecté
- Variables numériques converties en nombre (Sales, Profit, Discount, Quantity)
- Variables dates converties en format date (Order Date, Ship Date)
- Transformations effectuées en tenant compte du format régional (English - United States)

---

## Questions analysées

- Quel est le CA total et la rentabilité globale de l'entreprise ?
- Quelles catégories de produits sont les plus rentables ?
- Quelles régions génèrent le plus de revenus ?
- Les remises accordées impactent-elles la rentabilité ?

---

## Résultats clés

**Vue globale**  
L'entreprise a généré un CA total de 2 297 200,86 \$ pour un profit de 286 397,02 \$ sur 9 994 ventes. La marge moyenne de 12,03% est en dessous du benchmark e-commerce (15-20%), ce qui suggère des remises trop élevées ou des catégories peu rentables.

**Analyse par catégorie**  
La catégorie Furniture affiche une marge très faible de 3,88% contre 13,8% pour Office Supplies et 15,61% pour Technology. L'analyse des remises révèle que Furniture bénéficie des remises les plus élevées (17,39%). Une révision de la politique de remises sur cette catégorie pourrait améliorer significativement sa rentabilité.

**Analyse par région**  
La région West affiche les meilleures performances avec un CA de 725 457,82 $ et une marge de 21,95 \%. La région Central présente une marge négative de -10,41 \% malgré un CA correct de 501 239,89 \$. L'analyse révèle une remise moyenne de 24,04% dans cette région(la plus élevée de toutes). Une révision de la politique de remises dans la région Central est recommandée.

---

## Dashboard

Voir [Dashboard PDF](dashboard.pdf).

## Fichier Excel

Voir [Superstore Analysis](superstore-data-analysis.xlsx).
