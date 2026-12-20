# Rétro-conception du moteur 1.6 TDI CLHA (Volkswagen Golf 7)

**Du cycle thermodynamique à la pièce, et du modèle à la route.**

Projet personnel d'ingénierie mécanique (L2 Mécanique, Université de Lille) : je reconstruis l'équipage mobile du moteur diesel de ma propre voiture (pistons, bielles, vilebrequin) à partir des seules données publiques, puis je confronte le modèle aux performances réelles de la voiture.

![Coupe longitudinale du moteur modélisé dans Onshape](images/coupe_longi_iso.png)

## La question de départ

> Pourquoi le moteur de ma Golf 7 (1.6 TDI de 105 ch, code moteur CLHA) donne-t-il son couple maximal si bas dans les tours (250 N·m dès 1 500 tr/min), et qu'est-ce que cela impose aux pièces ?

## Démarche

Le projet suit l'ordre d'un bureau d'études : aucune pièce n'est dessinée avant de connaître les efforts qu'elle subit.

| Étape | Partie | Ce qu'on fait | Notebook |
|---|---|---|---|
| 0 | Données | caractéristiques publiées (Audi SSP 608) et liste des hypothèses | – |
| 1 | Cinématique | position, volume, vitesse et accélération du piston | `Cinématique golf 7 1.6 TDI CLHA` |
| 2 | Thermodynamique | cycle mixte avec l'air réel (CoolProp), pression p(θ) dans le cylindre | `Thermodynamique moteur CLHA GOL7 1.6 TDI` |
| 3 | Efforts | gaz, inertie, bielle, maneton, couple instantané des 4 cylindres | `Efforts et couple moteur CLHA` |
| 4 | Dimensionnement | vérification de chaque pièce, tableau des cotes pour la CAO | `Dimensionnement moteur CLHA` |
| 5 | CAO | pièces et assemblage à 1 degré de liberté dans Onshape | – |
| 6 | Boucle de retour | masses mesurées dans la CAO réinjectées dans le calcul des efforts | `Efforts et couple moteur CLHA` |
| 7 | Validation | comparaison avec le constructeur et l'essai ADAC, simulation de la voiture | `Validation données publiques CLHA` |

## Principaux résultats

| Comparaison | Modèle | Référence | Écart |
|---|---|---|---|
| Couple maximal | 258,2 N·m | 250 N·m (constructeur) | +3,3 % |
| Vitesse maximale | 193 km/h | 192 km/h (ADAC) | +0,5 % |
| 0-100 km/h | 10,9 s | 10,7 s (ADAC) | +2,1 % |
| Régime à 130 km/h en 5e | 2 565 tr/min | ≈ 2 500 tr/min (ADAC) | +2,6 % |
| Reprise 60-100 km/h en 3e | 6,1 s | 7,3 s (ADAC) | −16 % |

- **Efforts maximaux** (pleine charge, masses issues de la CAO) : 74,0 kN de force des gaz sur le piston, 72,1 kN de compression dans la bielle, 15,6 kN de traction dans la bielle à 5 000 tr/min.
- **Dimensionnement** : toutes les pièces sont vérifiées (axe de piston Ø29, bielle en I de 42 × 20 mm au flambement, maneton Ø48 × 22, tourillons Ø54 × 24, vis de bielle M8 × 1 classe 10.9).
- **Réponse à la question** : d'après le modèle, le plateau de couple de 1 500 à 2 750 tr/min correspond à une dose de gazole constante (environ 45 mg par cylindre et par cycle) avec environ 2 bar de suralimentation déjà disponibles à bas régime. Au-delà de 3 000 tr/min, c'est la puissance qui est plafonnée à 77 kW.
- **Question ouverte** : la reprise 60-100 km/h est plus rapide dans la simulation que dans la mesure ADAC. Le temps de réponse du turbo explique probablement une partie de l'écart ; des mesures OBD2 sur la voiture doivent trancher.

![Synthèse de la validation](figures/validation.png)

## Aperçu

| Pression dans le cylindre | Efforts et couple |
|---|---|
| ![Cycle](figures/cycle.png) | ![Efforts](figures/efforts.png) |

| Équipage mobile (Onshape) | Vue éclatée |
|---|---|
| ![Équipage mobile](images/equipage_iso.png) | ![Vue éclatée](images/eclate_iso.png) |

Coupe du cylindre 1 sur un tour de vilebrequin (0°, 90°, 180°, 270°) :

| 0° | 90° | 180° | 270° |
|---|---|---|---|
| ![0°](images/seq_0.png) | ![90°](images/seq_90.png) | ![180°](images/seq_180.png) | ![270°](images/seq_270.png) |

## Contenu du dépôt

```
notebooks/
  Cinématique golf 7 1.6 TDI CLHA.ipynb        étape 1
  Thermodynamique moteur CLHA GOL7 1.6 TDI.ipynb étape 2 (importe la cinématique)
  Efforts et couple moteur CLHA.ipynb            étape 3 (importe la thermodynamique)
  Dimensionnement moteur CLHA.ipynb              étape 4 (importe les efforts)
  Validation données publiques CLHA.ipynb        étape 7 (importe la thermodynamique)
figures/   graphiques produits par les notebooks
images/    rendus de la CAO Onshape (pièces, coupes, vue éclatée)
```

Chaque notebook exécute celui dont il dépend avec `%run` : il suffit d'ouvrir le dernier de la chaîne. Le notebook à importer est retrouvé par mots-clés dans le dossier courant, ce qui évite les problèmes d'accents dans les noms de fichiers sous macOS.

## Installation et exécution

```bash
pip install -r requirements.txt
jupyter notebook
```

Ouvrir ensuite un notebook du dossier `notebooks/` et exécuter sa cellule. Les cinq notebooks doivent rester dans le même dossier.

Bibliothèques utilisées :

| Bibliothèque | Rôle |
|---|---|
| NumPy | calcul vectorisé sur l'angle du vilebrequin, intégration du travail ∮p dV |
| Matplotlib | tous les graphiques |
| CoolProp | propriétés réelles de l'air (énergie interne, enthalpie, volume massique) |
| Jupyter / IPython | exécution des notebooks et import en chaîne avec `%run` |

Testé avec Python 3.13, NumPy 2.5, Matplotlib 3.11 et CoolProp 8.1. Le code reste compatible avec les versions de NumPy antérieures à 2.0 (`np.trapz` si `np.trapezoid` n'existe pas).

## Données et hypothèses

**Données publiées** : alésage 79,5 mm, course 80,5 mm, taux de compression 16,2, entraxe des cylindres 88 mm, ordre d'allumage 1-3-4-2, 250 N·m de 1 500 à 2 750 tr/min, 77 kW de 3 000 à 4 000 tr/min (Audi SSP 608) ; rapports de boîte MQ250 3,778 / 1,944 / 1,185 / 0,816 / 0,625 et pont 3,647 (angurten.de) ; Cx·S de 0,686 m² (Volkswagen) ; mesures de l'essai ADAC de 2013.

**Hypothèses principales** (non publiées, signalées dans le code) : longueur de bielle 140 mm, suralimentation 2,1 bar, excès d'air 1,4, pression maximale de combustion 150 bar, exposants polytropiques 1,35 et 1,30, pertes aux parois 15 %, rendement mécanique 0,85. Leur influence est étudiée dans les notebooks (études de sensibilité).

**Masses mobiles** : piston complet 0,776 kg et bielle complète 1,009 kg, mesurées dans la CAO Onshape (boucle de retour CAO → calcul).

## Limites

- Cycle idéalisé : combustion instantanée (pas de loi de Wiebe), air pur au lieu des gaz brûlés.
- Un seul point de fonctionnement calculé directement (2 000 tr/min, pleine charge).
- Dimensionnement statique, sans calcul en fatigue.
- CAO simplifiée : bloc schématique, volant plein au lieu d'un volant bimasse.
- Validation uniquement sur données publiques, en attendant des mesures OBD2.

## Sources

- Audi AG, *Self Study Programme 608 : The Audi 1.6l and 2.0l 4-cylinder TDI engines (EA288)*
- Volkswagen AG, *Programme autodidactique 514 : la nouvelle gamme de moteurs diesel EA288*
- ADAC, *Autotest VW Golf 1.6 TDI BlueMotion Technology Comfortline*, février 2013
- angurten.de, fiche technique Golf VII 1.6 TDI (105 PS), rapports de boîte
- Volkswagen Newsroom, aérodynamique de la Golf (Cx·S)
- J. B. Heywood, *Internal Combustion Engine Fundamentals*, McGraw-Hill
- I. H. Bell et al., « CoolProp », *Ind. Eng. Chem. Res.* 53(6), 2014

La liste complète, avec les liens, est dans le rapport technique du projet.

## Méthode de travail

Le code Python a été écrit avec l'aide d'un assistant d'intelligence artificielle (Claude, Anthropic), puis exécuté, relu et vérifié par moi ; chaque notebook contient ses propres auto-vérifications (cylindrée retrouvée, bilan d'énergie, cohérence des couples entre notebooks). Les choix de modélisation ont été discutés et validés étape par étape, et la CAO a aussi été construite à la main dans Onshape.

## Auteur

**Youri Dormieu--Sundo** — L2 Mécanique, Université de Lille
