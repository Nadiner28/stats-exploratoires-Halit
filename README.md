# stats-exploratoires-Halit

**Équipe :** Ryane Nadine HALIT · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** centrales électriques du monde ([fiche](catalogue/centrales/FICHE.md))

## Question

Nous avons voulu savoir ce qui distingue les centrales électriques du monde selon leur source d’énergie et leur région. Trois questions de départ : la puissance d’une centrale dépend-elle de son combustible ? La part des centrales renouvelables diffère-t-elle selon la région du monde ? Aux États-Unis en 2019, les éoliennes ont-elles un meilleur facteur de charge que les centrales solaires ?

## Jeu de données

*Global Power Plant Database* du World Resources Institute (2021), licence CC BY 4.0. Une ligne correspond à une centrale électrique (puissance, combustible, pays, région, année de mise en service, production). Après la préparation, nous avons gardé **34 934 centrales sur 34 936** : seules les 2 centrales de l’Antarctique ont été retirées, car elles sont hors des cinq régions étudiées.

## Reproduire l’analyse

```bash
git clone https://github.com/Nadiner28/stats-exploratoires-Halit.git
cd stats-exploratoires-Halit
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **La puissance dépend très fortement du combustible.** La centrale nucléaire médiane fait **1 888 MW**, la centrale à charbon **600 MW**, contre **27 MW** pour l’éolien et **5,8 MW** pour le solaire, soit environ 325 fois moins que le nucléaire (partie 4.1).
2. **La part des centrales renouvelables varie selon la région.** Elle atteint **82,3 %** des centrales en Europe contre **51,3 %** en Océanie. Le lien est significatif (khi-deux, p ≈ 10⁻²⁴²) mais faible (V de Cramér = 0,18) (parties 4.3 et 5.2).
3. **L’éolien a un facteur de charge bien supérieur au solaire aux États-Unis.** En 2019, le facteur de charge moyen est de **0,300** pour les éoliennes contre **0,184** pour le solaire : un écart de 0,116 (IC à 95 % : [0,109 ; 0,122], test de Welch p ≈ 10⁻¹⁸³). À puissance égale, l’éolien produit environ 63 % d’électricité de plus (partie 5.1).

![Puissance installée selon le combustible](figures/puissance_par_combustible.png)

*Lecture de la figure :* sur une échelle logarithmique, chaque boîte montre la puissance des centrales d’un combustible. Les boîtes du nucléaire et du charbon (autour de 1 000 MW) ne chevauchent presque pas celles du solaire, des déchets ou du stockage (autour de 5 MW) : la taille d’une centrale est d’abord une affaire de technologie.

## Limites

- **Couverture inégale de la base.** 42 % des centrales recensées sont dans les Amériques et moins de 2 % en Afrique ; les petites installations sont bien recensées en Europe, beaucoup moins ailleurs. Les comparaisons entre régions reflètent donc aussi la qualité des données de chaque pays.
- **Valeurs manquantes non aléatoires.** L’année de mise en service manque pour la moitié des centrales, et la production 2019 n’existe que pour les États-Unis : le résultat 3 ne se généralise pas aux autres pays.
- **Compter des centrales n’est pas mesurer de l’électricité.** Un parc solaire de 1 MW pèse autant qu’une centrale nucléaire de 5 000 MW dans les fréquences : 82 % de centrales renouvelables ne veut pas dire 82 % d’électricité renouvelable.
- **Corrélation n’est pas causalité.** La partie 4.5 montre que le lien apparent « centrales récentes = centrales plus petites » s’explique presque entièrement par le combustible (l’essor du solaire).
- **Variables absentes.** Le vent et l’ensoleillement des sites, les coûts, la demande locale ou la production hors des États-Unis ne sont pas dans les données : ils pourraient expliquer une partie des écarts observés.

## Répartition du travail

Projet réalisé seule par Ryane Nadine HALIT : toutes les parties du notebook, le README et la relecture.

## Usage de l'IA

J'ai utilisé Claude Code (Anthropic). Certains bouts de code ont été générés par Claude Code, ainsi que des propositions de rédaction des interprétations.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : le code de départ vient du modèle de notebook du cours.
