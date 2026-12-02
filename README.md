# Apple Store Data Warehouse (Oracle)

Conception et implémentation d'un entrepôt de données pour les magasins Apple Store, réalisées en équipe dans le cadre du module HAI708I (Entrepôt de données et big data) du Master Informatique de l'Université de Montpellier.

Le projet part d'une analyse de l'activité d'Apple (produits, sources de revenu, informations utiles à la prise de décision) pour identifier les opérations les plus importantes à suivre. Deux data marts en ont été tirés : **la gestion des ventes** et **la gestion des stocks**. Ils sont modélisés en schémas en étoile, implémentés sous Oracle, puis interrogés par des requêtes analytiques.

## Modélisation

### Data mart Ventes

La table des faits `Vente` enregistre chaque vente en magasin : produit vendu, magasin, employé, client, date, prix HT et TTC, et la note laissée par le client. Elle est reliée à cinq dimensions : `Client`, `Employe`, `Magasin`, `Produit` et `Dates`.

![Schéma en étoile de la gestion des ventes](./Rapport%20et%20slides/00000.PNG)

### Data mart Stocks

La table des faits `Stocks` est une photographie quotidienne du nombre d'unités disponibles, par produit, magasin, date et état (neuf ou reconditionné). Les dimensions `Magasin`, `Produit` et `Dates` sont partagées avec le data mart Ventes sous forme de vues, et la dimension `EtatType` combine l'état du produit et son type.

![Schéma en étoile de la gestion des stocks](./Rapport%20et%20slides/11111.PNG)

### Dimension Dates

La dimension `Dates` porte les attributs utiles à l'analyse dans le temps : jour de la semaine, semaine, mois, trimestre, année, saison, jour férié et période de promotion. C'est elle qui permet, par exemple, de comparer les stocks pendant et hors des promotions.

### Estimation de volumétrie

Le rapport estime la taille de l'entrepôt à partir des chiffres de vente réels d'Apple : environ 80 millions de ventes par an en Apple Store, soit plus d'un milliard de lignes dans la table `Vente` sur une quinzaine d'années, et plusieurs milliards de lignes par an pour la table `Stocks`.

## Requêtes analytiques

Le fichier `Requetes_analytiques.sql` contient une douzaine de requêtes, chacune précédée d'un commentaire qui explique la question métier à laquelle elle répond. Par exemple :

- évolution des ventes de chaque magasin au fil des années, pour repérer les magasins en déclin ;
- ventes par tranche d'âge des clients et par année, pour mieux cibler les campagnes ;
- produits les plus achetés par les clients qui sont aussi employés d'Apple ;
- chiffre d'affaires en France par note et par département du client ;
- nombre de ventes par magasin rapporté à sa superficie et à son nombre d'employés ;
- stock moyen par produit et par magasin pendant les périodes de promotion, ou pour les produits neufs ;
- chiffre d'affaires par année et par magasin avec sous-totaux et total général (`ROLLUP`) ;
- ventes et chiffre d'affaires croisés par année, magasin et type de produit (`CUBE`) ;
- ventes par couleur de produit et par sexe du client.

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `Creation_des_tables.sql` | Suppression des anciennes tables puis création des dimensions et de la table des faits |
| `Rempllissage.sql` | Jeu de données de test : clients, employés, 36 magasins (France, Espagne, Italie, Allemagne), produits (iPhone, Mac, AirPods, iPad), dates, ventes et stocks |
| `Requetes_analytiques.sql` | Requêtes analytiques commentées |
| `Rapport et slides/Rapport.pdf` | Rapport complet : analyse, choix de modélisation, volumétrie, vues et requêtes |
| `Rapport et slides/Slides.pdf` | Support de présentation |

## Stack technique

- Oracle Database, SQL et PL/SQL
- Modélisation dimensionnelle (schémas en étoile, dimensions partagées via des vues)
- Requêtes analytiques avec `GROUP BY`, `ROLLUP`, `CUBE` et `CASE`

## Installation et exécution

### Prérequis

- Une base Oracle : un serveur Oracle existant, ou une installation locale d'Oracle Database Express Edition (XE)
- Un client SQL : SQL*Plus ou Oracle SQL Developer

### 1. Cloner le projet

```bash
git clone https://github.com/SateaMall/Apple-Data-WareHouse.git
cd Apple-Data-WareHouse
```

### 2. Se connecter à la base

```bash
sqlplus utilisateur/motdepasse@//localhost:1521/XEPDB1
```

Adaptez l'utilisateur, le mot de passe et l'adresse à votre base.

### 3. Créer les tables

Le script supprime d'abord les tables existantes, il peut donc être relancé sans erreur.

```sql
@Creation_des_tables.sql
```

### 4. Remplir l'entrepôt

```sql
@Rempllissage.sql
COMMIT;
```

### 5. Lancer les requêtes analytiques

```sql
@Requetes_analytiques.sql
```

Dans SQL Developer, il suffit d'ouvrir chaque fichier et de l'exécuter comme script (F5), dans le même ordre.

## Auteurs

- Mohamad Satea Almallouhi
- Gurgun Dayioglu
- Loreena Barrere
- Thomas Razafimbahoaka
