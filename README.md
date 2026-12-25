# Rapports de ventes avec SQL (base Chinook)

![Ventes par genre](genres.png)

## Problématique
Qu'est-ce qui génère les ventes d'une boutique de musique en ligne : quels pays, genres, artistes et clients ?

## Données
Base d'exemple Chinook (version SQLite), ventes de 2021 à 2025.

## Démarche
Requêtes SQL (agrégations, jointures, classements) exécutées dans Google Colab.

## Résultats
- Chiffre d'affaires total : 2 328,60 $
- Ventes stables, entre 449 $ et 481 $ par an
- USA : premier marché, environ 22 % des ventes
- Rock : environ 35 % des ventes ; les 4 premiers genres en font près de 74 %
- Artiste le plus vendu : Iron Maiden (138,60 $)
- Ventes peu concentrées : les 10 meilleurs clients en représentent environ 19 %

## Recommandation
Mettre en avant le Rock, le Latin et le Metal, et tester des offres de fidélité pour augmenter les achats par client. Leur effet reste à mesurer.

## Outils
SQL (SQLite), Python (pandas, matplotlib), Google Colab
