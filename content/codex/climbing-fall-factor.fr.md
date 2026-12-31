---
title: "Facteur de chute"
stage: evergreen
date: 2024-09-16
---
# Facteur de chute

Le facteur de chute mesure la dureté d'une chute. Plus il est élevé, plus la chute est dure pour le grimpeur, l'assureur et les points.

## Formule

```
Facteur = hauteur / longueur
```

La **hauteur de chute** est environ le double de la distance au-dessus du dernier point, plus le mou. La **longueur de corde** est celle entre l'assureur et le grimpeur : c'est elle qui absorbe l'énergie.

![Trois chutes en grande voie : 4 m de chute sur 10 m de corde, 4 m sur 5 m, puis 10 m sur 5 m sans aucun point](/files/climbing/fall-factor.fr.svg "Le trait plein est la corde, le trait rouge la chute.")

La hauteur seule ne dit donc rien : les deux premières chutes font 4 m, mais le facteur de la deuxième est deux fois plus élevé. En escalade, le maximum est 2 : une chute sous le relais, sans aucun point.

> **Remarque :** c'est un facteur théorique. Les frottements dans les dégaines empêchent une partie de la corde de s'allonger : le [facteur réel est souvent plus élevé](https://www.pierre-blanche-escalade.fr/conseils/fiche-s%C3%A9curit%C3%A9-n9-facteur-de-chute-et-force-de-choc).

## Force de choc

C'est l'effort que la corde transmet au grimpeur quand elle arrête la chute. Elle dépend du facteur de chute, du poids du grimpeur et de la corde.

| Facteur | Situation | Grimpeur | Assureur | Dernier point |
| --: | --- | --: | --: | --: |
| 0,3 | Courante en falaise | 2,5 kN | 1,5 kN | 4 kN |
| 0,7 | Début de longueur | 3 kN | 2 kN | 5 kN |
| 1 | Départ du relais | 4 kN | 2 kN | 6 kN |
{caption="Mesures de [Petzl](https://www.petzl.com/fr/fr/sport/conseils-techniques/performance-et-information-produits/efforts-en-jeu-lors-dune-chute/CORDES-chute-efforts_SPO_a77w0000000KywPAAS.html) avec deux personnes de 80 kg, une corde de 9,2 mm et un GRIGRI 2."}

- Le dernier point subit le plus gros effort : celui du grimpeur et celui de l'assureur s'ajoutent.
- La corde glisse plus dans un Reverso que dans un GRIGRI. L'effort sur le point peut [baisser de 30 %](https://www.petzl.com/fr/fr/sport/conseils-techniques/performance-et-information-produits/influence-de-lappareil-dassurage/CORDES-chute-influence-appareil_SPO_a77w0000000KywFAAS.html), mais la chute est plus longue et plus difficile à arrêter.
- Le test de la norme est plus dur, avec un [facteur de 1,77](https://www.petzl.com/fr/fr/sport/conseils-techniques/performance-et-information-produits/a-quoi-correspond-la-force-de-choc-dune-corde--/CORDES-force-choc-tableau_SPO_a77w0000000Kyw0AAC.html) et une masse en métal. Voir les valeurs dans [Cordes](ropes.fr.md#classification-norme-en-892).

## Selon la situation

| Situation | Facteur | Remarques |
| --- | :-: | --- |
| Moulinette | Proche de 0 | Corde tendue |
| Top rope solo, corde ancrée en bas | Bien inférieur à 1 | Toute la corde absorbe |
| Top rope solo, corde ancrée au sommet | 1 au plus | Augmente avec le mou, près de l'ancrage |
| Rappel | 1 au plus | Proche de 0 si la corde reste tendue |
| En tête, en falaise | Moins de 1 | Plus élevé près du sol |
| En tête ou lead rope solo, au départ du relais | Jusqu'à 2 | Clipper un point au plus vite |
| Vache, au-dessus du relais | Jusqu'à 2 | Voir plus bas |
| Via ferrata | Plus de 5 possible | Longe avec absorbeur obligatoire |

### Sur une vache

Le facteur ne vaut que pour une corde dynamique. Une sangle ne s'allonge presque pas : même une petite chute donne un effort énorme.

> **Attention :** DMM a cassé une sangle Dyneema de 60 cm, avec un nœud, en laissant tomber [85 kg de 60 cm](https://www.neice.com/2013/10/slings-at-anchors/). C'est seulement un facteur 1. Toujours garder la vache tendue, et ne jamais monter au-dessus du relais.

### En via ferrata

La longe glisse le long du câble jusqu'à l'ancrage du dessous : la chute peut être bien plus longue que la longe. Le facteur peut dépasser [5 si les ancrages sont à plus de 3 m](https://www.cas-gruyere.ch/wp-resources-locales/Courses-et-formations/Documentations-techniques/conseils-techniques-via-ferrata.pdf). Une vache d'escalade ne suffit pas.

## Réduire le facteur

- Clipper un premier point solide dès le départ du relais. C'est lui qui subit la chute la plus dure.
- Mettre plus de points au début d'une longueur : il y a encore peu de corde pour amortir.
- Rallonger les dégaines quand la voie n'est pas droite, pour limiter les frottements.
- Laisser l'assureur bouger un peu, si le terrain le permet.
