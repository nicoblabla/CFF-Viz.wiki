<div align="center">
<h1>Bienvenue sur le Wiki de CFF-Viz !</h1>
<img src="https://user-images.githubusercontent.com/1577282/208927592-cdc23cb4-d97d-4247-9f92-436cbe621d06.png" width="30%">
</div>

<div align="justify">

# 1. Contexte

Dans le cadre du cours de visualisation de l'information du Master HES-SO, les étudiants sont amenées à réaliser un projet dans lequel ils doivent présenter visuellement un set arbitraire de données. Ce projet **doit** être **interactif** et avoir un **public cible** et un **objectif** qui soient **précis** et **clairement définis**.

# 2. But du projet

Minimum-Valuable-Project (MVP) :

* Visualisation du trafic ([**données _data.sbb_**](https://data.sbb.ch/explore/dataset/actual-data-sbb-previous-day/information/) ou [**données _opentransportdata_**](https://opentransportdata.swiss/en/dataset/timetable-2022-gtfs2020))
* Visualisations des retards ([**données _data.sbb_**](https://data.sbb.ch/explore/dataset/actual-data-sbb-previous-day/information/))
  * "Statistiques" sur les lieux avec le plus de retard avec des Heatmaps
  * "Statistiques" sur les jours de la semaine où il y a le plus de retard
  * "Statistiques" sur les tranches horaires des journées où il y a le plus de retard
  * "Statistiques" autres ...
* Visualisation des gares ([**données _opentransportdata_**](https://opentransportdata.swiss/en/dataset/timetable-2022-gtfs2020))
* Visualisations des projets de construction ([**données _data.sbb_**](https://data.sbb.ch/explore/dataset/construction-projects/information/))

Nice-To-Have (NTH) :

* Visualisation des magasins des gares ([**données _data.sbb_**](https://data.sbb.ch/explore/dataset/offnungszeiten-shops/information/))
* Visualisation des informations de trafic en direct ([**données _data.sbb_**](https://data.sbb.ch/explore/dataset/rail-traffic-information/information/))

# 3. Démarche proposée

Le travail sera organisé de la manière suivante :

* Analyse :
  + Définition du public cible du projet
  + Définition de l'intention/objectif du projet
  + Sélection du set de données
  + Rapide état de l'art pour **s'inspirer** et **avoir une idée de ce qu'il est possible de faire**
  + Décider de la façon exacte dont les données seront représentées :
     - *Exemple :* Montrer les retards jour après jour, ou avec moyenne sur une semaine/un mois, tout d'un coup, ... ?

- Conception :
  + **Déjà réfléchir intensément à la mise en place des concepts vus en classe**
  + Réalisation des différentes maquettes UI
  + Répartition du travail entre les membres du groupes

* Implémentation : 
  + Visualisation des retards
    - Retards pour chaque lignes. Plus il y a de retards entre deux villes, plus la ligne sera rouge.
    - Retards selon le type de train (IR, IC, RE, etc)
    - Retards selon la gare
  + Visualisation des incidents, travaux et autres données statiques
  + Visualisation du trafic
  + **Tout en s'assurant, à chaque étape du développement, que les concepts vus en classe sont toujours respectés**

# 4. Liens

- [**CFF-VIZ [.pdf]**](https://github.com/nicoblabla/CFF-Viz/files/10296027/CFF-VIZ.pdf)
* [**Argumentations**](Argumentations)
* [**Documentations**](Documentations)
* [**Points importants**](Points-importants)
* [**Références**](Références)

</div>