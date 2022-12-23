# 1. Concepts

<div align="justify">

## 1.1. Color Guidelines

L'objectif principal était de rendre le site le plus accessible possible pour tous les utilisateurs. Pour atteindre cet objectif, les cartes Google Maps ont été modifiées pour les rendre moins complexes et limité le nombre de couleurs utilisées. Les couleurs des lignes ont également été choisies de manière à s'adapter à un maximum de types de daltonisme. Pour ce faire, l'extension Chrome "Colorblindly" a été utilisée, permettant de simuler différents types de daltonisme sur une page web. Afin de sélectionner les couleurs les plus adaptées, un site web proposant différentes palettes de couleurs "colorblind friendly" a également été utilisé. Ce site est recensé dans la section "Références" du wiki. La taille des lignes varie en fonction du retard de la ligne, ce qui permet d'avoir un repère supplémentaire en plus de la couleur.

Ci-dessous, la carte vue avec le type de daltonisme le plus commun, la deutéranomalie, grâce à Colorblindly. On remarque que les lignes sont toujours facilement reconnaisables.

<div align="center">
<img src="https://user-images.githubusercontent.com/58853802/209204613-80d4ed3b-a752-416b-80ca-b721a8a3e740.png" width="90%" />
</div>

De plus, la présence d'un light/dark-mode peut permettre à des personnes atteintes de daltonisme, et autres types de maladies de la vue, de pouvoir choisir le mode le plus adapté à leur problème.

## 1.2. Typography Guidelines

Pour améliorer la lisibilité du site, une police sans-sérif a été choisie. Cette police présente des traits uniformes et est considérée comme plus lisible sur écran que les polices à empattements. Le texte est également toujours affiché en noir sur fond blanc ou en blanc sur fond noir (night mode), afin de maximiser la lisibilité et de réduire la fatigue oculaire. Ces choix visent à rendre l'expérience sur le site agréable et fluide pour tous les utilisateurs.

## 1.3. Preattentive processing & Gestalt Laws

### 1.3.1. Gestalt, loi de la continuation

Quand le mode "Delay by station" est activé sur la page "CFF Delays", il est possible de deviner les principales lignes de chemins de fer grâce à la loi de la continuation de Gestalt. Cette loi de perception visuelle suggère que l'esprit humain a tendance à compléter les formes et à les relier entre elles de manière cohérente, ce qui facilite la reconnaissance des lignes de chemins de fer.

**Delay by line :**

<div align="center">
<img src="https://user-images.githubusercontent.com/58853802/209172056-ed759ae3-a796-4f98-88d2-23cfd51e9be3.png" width="95%" />
</div>

\
**Delay by station :**

<div align="center">
<img src="https://user-images.githubusercontent.com/58853802/209171960-0dfcadaf-a7a3-45d2-93c0-23658a778416.png" width="95%" />
</div>

### 1.3.2. Gestalt, le principe de Good Figure

Sur le logo de CFF-Viz, on peut y remarquer le principe de Good Figure de Gestalt. En effet, naturellement, l'oeil humain est capable de détecter et de séparer la paire de jumelles au centre de l'image, du reste du logo CFF.

<div align="center">
<img src="https://user-images.githubusercontent.com/1577282/209217363-2a286ac3-1184-450f-a179-0fd772b3a301.png" width="30%" />
<img src="https://user-images.githubusercontent.com/1577282/209218734-764d0c5f-9575-479a-a312-641778ff7291.png" width="30%" />
</div>

## 1.4 Simplify

Pour améliorer la lisibilité des cartes Google Maps, certaines modifications ont été apportées afin de retirer les éléments inutiles à l'application (points d'intérêts, routes, etc...) et de ne conserver que le strict nécessaire (frontières, régions, noms de villes, etc...). Cela permet de rendre les cartes plus claires et plus faciles à comprendre pour les utilisateurs.

## 1.5. F

On sait (voir : [**Improving Website Scannability for UX Design Success**](https://xd.adobe.com/ideas/process/user-testing/process-user-testing-website-scannability-for-ux/)) que l’œil humain lit plus naturellement des textes séparés en plusieurs petits paragraphes, que des longs textes.

C'est pourquoi les textes d'explication des 2 pages ont été formaté selon cette logique :

<div align="center">
<img src="https://user-images.githubusercontent.com/1577282/209345579-7d577090-d4f8-4aef-bf09-b8811973a9a1.png" width="35%" />
<img src="https://user-images.githubusercontent.com/1577282/209345651-e22064cc-059d-4e49-9f6c-b9c636bb9afe.png" width="35%" />
</div>

# 2. Améliorations

## 2.1. Live Feed Data

Nous avons conscience que, pour une application dédiée à la visualisation de données de trains, il serait des plus pertinents de mettre régulièrement à jour les données sur les retards (toutes les 5 minutes grâce à l'API) et les données de la visualisation des trains (l'horaire des trains change environ 4 à 5 fois par mois). Néanmoins, cela nécessiterait une charge de travail supplémentaire conséquente en temps et en ressources. En effet :
* L'API ne dispose pas d'une bonne documentation et il est donc relativement chronophage de la prendre en main. Nous avons essayé de l'utiliser un certain temps, mais avons conclu que nous perdrions trop de temps.
- Télécharger, compiler et stocker de nouvelles données de façon aussi fréquente nécessite des ressources de stockage et de calcul supplémentaires.

## 2.2. Plus de data

Nous sommes également conscients qu'avoir plus de données sur les retards nous aurait permis d'avoir des statistiques plus pertinentes sur les retards : typiquement, nous aurions également pu proposer un filtre des retards par mois, en plus des jours et des heures. Malheureusement, les données de retards étant mises à disposition chaque jour pendant 24 heures avant d'être remplacées par le jour suivant, nous n'avons pu récolter que les données depuis le lancement du projet (environ) jusqu'au jour de la présentation (donc celle du 22 décembre).

## 2.3. Responsiveness

Ayant réalisé une application web (et donc accessible à tous types d'appareils), nous aurions aimé la rendre un peu plus responsive. Nous sommes conscients que l'application s'affiche bien sur des appareils disposant d'un format d'image proche du 16:9. Cependant, pour les appareils ayant un format d'image 1:1 et moins, seule la première page s'affiche correctement. Néanmoins, faute de temps, nous n'avons pas pu aller plus loin.

## 2.4. Un peu gourmand

L'application peut demander pas mal de ressources pour visualiser les trains qui se déplacent sur la carte. Nous avons tout de même grandement amélioré les performances en ajoutant des filtres sur les types de trains et les agences, et surtout en changeant la manière dont on affichait les points (dessin directement sur le **canvas**, plutôt que sur la **map de Google**). Néanmoins, nous sommes conscients que l'application pourrait gagner en optimisation.

</div>