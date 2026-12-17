# Superhero Store — Sales Analytics Dashboard

## Présentation du projet

**Superhero Store** est un projet de Business Intelligence réalisé avec **Microsoft Power BI**. Il propose un tableau de bord interactif consacré au suivi des ventes, à l'analyse des clients et à la performance des produits.

Le rapport met à disposition des indicateurs de vente et de quantité, des comparaisons avec la période précédente (N-1), ainsi que des vues détaillées permettant d'explorer les résultats selon les produits, les catégories et les profils de clients.

## Objectifs

- Suivre le chiffre d'affaires, les quantités vendues et le nombre de ventes.
- Comparer les performances avec la période précédente (N-1).
- Analyser les ventes par catégorie, sous-catégorie et produit.
- Étudier la contribution des clients et des types de clients.
- Identifier les meilleurs produits ou clients à l'aide d'une sélection Top N.
- Accéder à des informations plus détaillées grâce à la navigation et au drillthrough.

## Organisation du rapport

Le fichier Power BI contient quatre pages.

### 1. Vue principale

La page d'accueil présente une synthèse des performances commerciales.

**Indicateurs principaux :**
- Total des ventes.
- Total des quantités vendues.
- Nombre total de ventes.
- Nombre de ventes de la période précédente (N-1).
- Variation du nombre de ventes.
- Quantité de la période précédente (N-1) et variation.
- Ventes de la période précédente (N-1) et variation.

**Analyses et filtres :**
- Évolution du total des ventes.
- Répartition du chiffre d'affaires par catégorie.
- Analyse des ventes par type de client.
- Filtres par produit, sous-catégorie, type de client, client et catégorie.

### 2. Client

Cette page est consacrée à l'analyse de la clientèle.

Elle comprend notamment :
- Le chiffre d'affaires par client.
- Une vue tabulaire des clients et des types de clients.
- Les ventes, quantités et nombres de ventes associés aux clients.
- Un filtre de sélection Top N.
- Des filtres par client, type de client, produit, sous-catégorie et catégorie.

Cette page permet de comparer la contribution des clients à l'activité commerciale.

### 3. Détail

La page **Détail** est une page de drillthrough. Elle permet d'accéder à une vue plus précise à partir d'un contexte de sélection portant sur un produit et/ou un client.

Le tableau détaillé expose notamment :
- Identifiant client.
- Code produit.
- Description du produit.
- Code de sous-catégorie.
- Description de la catégorie.
- Nom et prénom du client.

Les filtres de drillthrough identifiés dans le rapport portent sur la description du produit et le nom du client.

### 4. produits

Cette page se concentre sur la performance du catalogue de produits.

Elle présente notamment :
- Le chiffre d'affaires par produit.
- Une vue tabulaire par catégorie, sous-catégorie et produit.
- Le total des ventes.
- Le total des quantités.
- Le nombre total de ventes.
- Une sélection Top N.
- Des filtres par produit, sous-catégorie, catégorie, client et type de client.

Elle facilite l'identification des produits qui contribuent le plus aux ventes.

## Indicateurs et mesures

| Mesure | Description |
|---|---|
| Total Vente | Montant total des ventes |
| Total Quantité | Quantité totale vendue |
| Total Nombre de Vente | Nombre total de ventes |
| Total Nombre Vente (N-1) | Nombre de ventes sur la période de comparaison précédente |
| Variation Total Nombre Vente | Variation du nombre de ventes par rapport à N-1 |
| Total Quantité (N-1) | Quantité de la période précédente |
| Variation Total Quantité | Variation des quantités par rapport à N-1 |
| Total Vente (N-1) | Montant des ventes de la période précédente |
| Variation Total Vente | Variation des ventes par rapport à N-1 |

Les mesures et leurs libellés sont repris du modèle du rapport. La formule exacte des variations et la période utilisée pour N-1 dépendent des expressions DAX et de la configuration du modèle.

## Dimensions d'analyse

Les champs observés dans les visualisations permettent de segmenter les résultats selon les dimensions suivantes :

- **Client :** identifiant, nom, prénom et type de client.
- **Produit :** code et description du produit.
- **Catégorie :** catégorie et sous-catégorie du produit.
- **Paramètre Top N :** sélection d'un classement limité aux premiers éléments.

## Interactivité

Le rapport utilise des segments de filtrage, des interactions entre visuels, une sélection Top N et une page de drillthrough.

L'utilisateur peut filtrer les données selon les dimensions disponibles, sélectionner un élément dans un graphique pour examiner les résultats associés et accéder à la page **Détail** pour approfondir l'analyse d'un produit ou d'un client.

## Outil utilisé

- **Microsoft Power BI Desktop** : création des visualisations, modélisation et conception du rapport.

## Source des données

La source de données d'origine n'a pas pu être identifiée avec certitude à partir des éléments de définition du rapport analysés. Elle est donc à compléter par l'auteur du projet.

> **À compléter :** ajouter ici le nom du jeu de données, son URL ou l'origine de la base de données, ainsi que la période couverte et la date de dernière actualisation, si ces informations sont disponibles.

## Structure du dépôt

```text
.
├── superhero_store.pbix
└── README.md
```

## Utilisation

1. Clonez ou téléchargez le dépôt GitHub.
2. Ouvrez le fichier `superhero_store.pbix` avec Microsoft Power BI Desktop.
3. Consultez les pages **Vue principale**, **Client**, **Détail** et **produits**.
4. Utilisez les segments pour filtrer les données.
5. Explorez les classements Top N et utilisez le drillthrough pour accéder aux détails.

## Limites et précautions d'interprétation

- Les résultats affichés dépendent des données intégrées au fichier Power BI.
- La source et la période de référence doivent être documentées pour interpréter correctement les résultats.
- Les comparaisons N-1 dépendent de la logique temporelle définie dans les mesures DAX.
- Le rapport ne garantit pas une actualisation automatique de la source de données.

## Auteur

Projet de Business Intelligence réalisé avec **Microsoft Power BI** Par **Josias Nteme**.

---

*Superhero Store — Sales Analytics & Business Intelligence.*
