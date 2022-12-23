# 1. Deliverables

* La présentation peut directement être trouvé ici : [**CFF-VIZ [.pdf]**](https://github.com/nicoblabla/CFF-Viz/files/10296027/CFF-VIZ.pdf) !
* Le projet peut être trouvé ici : [**Déployé avec GitHub Pages**](https://nicoblabla.github.io/CFF-Viz/) !

# 2. Choix des données

<div align="justify">

Notre projet étant centré sur les CFF (et autres compagnies de transports Suisses), les données utilisées dans le cadre de ce projet proviennent sans surprise des endroits suivants :

* [**La plateforme open data des CFF**](https://data.sbb.ch/pages/home/)
* [**La plateforme open data pour la mobilité en Suisse**](https://opentransportdata.swiss/fr/)

Plus précisément les données concernant la visualisation du trafic ont été récupérées [**ici**](https://opentransportdata.swiss/en/dataset/timetable-2022-gtfs2020), et celles concernant la visualisation des retards [**ici**](https://data.sbb.ch/explore/dataset/actual-data-sbb-previous-day/information/).

Les données des retards fournies par les CFF sont mises à jour, chaque jour, avec les retards du **jour précédent** et ne sont disponibles que 24h. Dès lors, pour avoir un échantillon suffisamment pertinent, nous conservons et compilons les données à partir du **19 octobre** et jusqu'au **22 décembre** (jour de la présentation).

</div>

# 2. Intention, message à transmettre, public

<div align="justify">

***Info :** Dans le cadre de ce projet le terme CFF désigne l'ensemble des compagnies ferroviaires de Suisse.*

## 2.1. Public cible

Personnes passionnées par les CFF, personnes curieuses des CFF.

## 2.2. Intention

L'objectif du projet est de mettre à disposition une plateforme en ligne, permettant d'obtenir des informations concernant les CFF. Elle permet  aux passionnées comme aux curieux, de visualiser le système ferroviaire en Suisse et de s'y intéresser :

1. Tout d'abord, la première page montre de multiples informations concernant les train en Suisse. L'idée est de fournir d'entrée de jeu des "fun facts" permettant d'attirer l'attention et l'intérêt de l'utilisateur. De plus, bien qu'amusants et surprenants, ces faits permettent à l'utilisateur de s'informer très rapidement sur l'étendue du système ferroviaire en Suisse. Passionnées comme curieux, y trouveront leur compte.

2. La seconde page permet de visualiser le retard le long de différentes lignes ou pour les stations (gares). Grâce au code couleur, il est aisé de visionner quels sont les trajets ou les stations en Suisse qui emmagasinent le plus de retards. Avec les filtres, il est également possible de les affiner par jour et par heure. Cette page intéresse les curieux car il est très facile d'avoir une vue d'ensemble des retards en Suisse. Néanmoins, elle intéresse surtout les passionnés qui peuvent s'amuser avec les différents filtres et obtenir plus d'informations sur les retards en passant la souris sur les lignes ou les stations :
   1. Le trajet de la ligne ou le nom de la station.
   2. Le nombre de train (en quelque sorte le nombre d'échantillon) sur lequel le retard moyen a été calculé.
   3. Le retard moyen le long de la ligne ou pour la station.
   4. Le nombre de trains annulés.

3. La troisième page permet de visualiser une journée typique des trains en Suisse (1). Il est possible de changer la vitesse de la simulation afin de rendre la visualisation plus intéressante. L'utilisateur peut également filtrer les trains qu'il souhaite afficher par type ou selon l'agence (compagnie de trains). C'est une page qui s'adresse autant aux curieux voulant voir des points bouger sur une carte, qu'aux passionnés souhaitant visualiser seulement certains types de train.

***(1)** Les données des CFF contiennent également les horaires de trains français et allemands ne passant jamais par la Suisse.*

## 2.3. Message à transmettre

Il n'y a pas de message a proprement parlé. L'objectif de cette plateforme est de permettre aux utilisateurs de s'informer et de s'intéresser au système ferroviaire en Suisse. Il est évident néanmoins que des conclusions peuvent être tirées grâce aux informations contenues sur la plateforme : Un utilisateur pourra, par exemple, se forger un avis sur des régions de Suisse trop peu desservies (nombre de trains) ou trop mal desservies (retards/annulations) comparées à d'autres.

</div>

# 3. Représentation & Interaction

<div align="justify">

## 3.1. Page 1 - Informations générales

### 3.1.1. Représentation

Pour la première page, nous avons fait le choix de représenter les informations avec des icônes et des compteurs qui s'incrémentent à l'ouverture de la page. Ces données sont toutes de nature très différentes et ont pour objectif d'apporter **ensemble** une vue d'ensemble de l'étendu du système ferroviaire en Suisse. Le choix logique, selon nous, était de représenter chacune de ces données de façon individuelle. L'utilisation de diagram ou de charts aurait ici été peu pertinente.

<div align="center">
<img src="https://user-images.githubusercontent.com/1577282/208982356-b6f274d2-4f2f-41c2-92ef-ce3d22b80993.png" width="60%" />
</div>

### 3.1.2. Interaction

L'interaction sur la page d’accueil est limitée au bouton permettant d'alterner entre les modes jour/nuit.

## 3.2. Page 2 - Retards des trains

### 3.2.1. Représentation

Pour la deuxième page, nous avons fait le choix de représenter les informations sur une carte. Dès le départ, notre idée était de voir les retards aussi bien par lignes que par stations. Nous souhaitions également permettre de voir où les retards et les annulations sont les plus fréquents et pouvoir tirer des conclusions sur les facteurs qui peuvent y être liés, tels que la géographie de la Suisse (montagne, plaine, ville), les conditions météorologiques (neige, froid) ou autres raisons auxquels l'utilisateur pourrait penser. Dès lors, la carte était pour nous le moyen plus visuel et le plus facile à comprendre pour représenter ces informations.

<div align="center">
<img src="https://user-images.githubusercontent.com/58853802/209135268-19fad847-c0df-4347-8709-e702f08e7701.png" width="95%" />
</div>

### 3.2.2. Interaction

L'interaction est séparée entre deux zones principales, la carte et les contrôles.

- La carte est interactive. Il est possible de zoomer et de se déplacer afin de l'explorer. De plus, passer le curseur au-dessus d'une ligne fait apparaître une fenêtre pop-up contenant des informations plus détaillées la concernant.

- Les contrôles situé sur le côté droit de la carte permettent à l'utilisateur de modifier les données affichées sur la carte. Deux types de retards sont proposés, par ligne et par station. Les retards peuvent ensuite être filtrés par jour et par heure ou alors simplement afficher la totalité des données.


## 3.3. Page 3 - Visualisation des trains

### 3.3.1. Représentation

Pour la troisième page, nous avons fait le choix de montrer les trains sur une carte également. Les trains en Suisse parcourent de longues distances, et les données des CFF contiennent également des trains traversant les frontières vers les 4 pays voisins, voir simplement des trains français ou allemand ne rentrant jamais sur le sol Suisse. Représenter ces déplacements sur une carte était donc le meilleur moyen de les visualiser de manière claire et concise.

Sur une carte cela donne également une excellente idée de l'étendue du réseau ferroviaire Suisse et de la manière dont il relie différentes régions et pays. Il est, par exemple, facile de deviner les axes le long desquels les trains évoluent (ex: Genève <-> Zürich passant par Yverdon/Neuchâtel, ou Lausanne <-> St-Gall passant par Fribourg/Berne).

<div align="center">
<img src="https://user-images.githubusercontent.com/58853802/209134933-ceb1f979-e413-4e6d-b1ed-0c49de0c6189.png" width="95%" />
</div>

### 3.3.2. Interaction

L'interaction est séparée entre deux zones principales, la carte et les contrôles.

- La carte est interactive. Il est possible de zoomer et de se déplacer afin de l'explorer.

- Les contrôles situé sur le côté droit de la carte permettent à l'utilisateur de modifier l'heure, la vitesse d'écoulement du temps ainsi que de filter les trains affichés. Le filtrage permet de trier les trains par type de train(IC, IR , S,...) ou par agences(CFF, BLS, TransN, ...) grâce à des checkbox dans deux listes déroulantes.


</div>

# 4. Critique outil(s) utilisé(s)

<div align="justify">

## 4.1. Critique des outils

### 4.1.1. Application web

Dès le départ nous nous sommes dirigées sur la création d'une application web. En effet, nous souhaitions avoir une grande liberté de création que le web nous offrait tout particulièrement. Visuellement, et à l'exception de quelques détails, nous avons pu relativement facilement (notamment grâce au CSS et à Bootstrap) donner l'aspect visuel que l'on souhaitait à notre application :
* Nous avons pu offrir aux utilisateurs atteint de différents types de daltonismes, la possibilité d'apprécier notre application. Les couleurs ont été facilement personnalisées, grâce au CSS et à Bootstrap, et choisies d'après différentes ressources en la matière ([Extension Colorblindly](https://chrome.google.com/webstore/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg?authuser=1?authuser=1&gclid=Cj0KCQiA-oqdBhDfARIsAO0TrGFJxoaJ6qyEwYo_tqCmD9QYPnYJ3mhDOAUaVEpOtX2tcNSFEalrbLIaApMYEALw_wcB) et [Coloring for Colorblindness](https://davidmathlogic.com/colorblind/#%23D81B60-%231E88E5-%23FFC107-%23004D40)).
- Nous avons pu offrir à l'utilisateur le choix d'avoir le site en light ou en dark mode pour prévenir, ou du moins ralentir, la fatigue des yeux.
* Grâce à notre application web déployée directement avec GitHub, elle est accessible au plus grand nombre, ce qui était justement le but : application dédiée aux passionnés et aux curieux.
- Notre application peut alors, grâce au web, être visualisée sur différents types d'appareils. Dès lors, nous aurions souhaité rendre l'application plus responsive mais n'avons pas pu le faire par manque de temps. Néanmoins, du moment que l'appareil utilisé possède un format d'image plus proche du 16:9 que du 1:1, alors l'application s'affiche bien.

### 4.1.2. Préparation des données

Pour la préparation des données "statistiques" (sur les retards), nous avons utilisé la librairie Pandas en Python avec un Notebook Jupyter. Les moyennes des retards par lignes ou par stations et par tranche journalière ou tranche horaire, ont dû être calculé préalablement avant d'être utilisé. En effet, les données fournies par les CFF ne présentent aucune statistique de ce style. Nous avons du réaliser ces moyennes nous-mêmes et Python était pour nous le meilleur outil pour cela.

Pour la préparation des données de visualisation des trains, nous avons simplement utilisé le JavaScript. Le Python aurait également fonctionné, mais il ne fallait ici que nettoyer des données, pas de statistiques plus ou moins "complexes" à réaliser. Il s'agissait d'extraire des informations de 4 jeux de données différents uniquement celles qui nous intéressent dans le cadre de notre application.

## 4.2. Liste des outils utilisées

Développement de l'application :

* HTML5
* JavaScript
* CSS
* Bootstrap 5

Aide pour application adaptée à tous :

* [Extension Colorblindly](https://chrome.google.com/webstore/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg)
* [Coloring for Colorblindness](https://davidmathlogic.com/colorblind)

Versioning & Déploiement :

* GitHub

Préparation des données :

* Python / Pandas / Jupyter
* JavaScript

Création du logo :

* Adobe Photoshop CS6

</div>
