---
title: "Fall factor"
stage: evergreen
date: 2026-12-31
description: An informative sheet on fall factor in climbing, explaining its significance, calculations, and how it impacts safety during climbs.
tags:
  - climbing
  - safety
category: Ascent
toc: true
---
# Fall factor

> **Note:** This page is an AI translation of the [French note](climbing-fall-factor.fr.md).

The fall factor measures how hard a fall is. The higher it is, the harder the fall is on the climber, the belayer and the protection.

## Formula

```
Factor = height / length
```

The **height of the fall** is about twice the distance above the last piece, plus the slack. The **length of rope** is the length between the belayer and the climber: this is what absorbs the energy.

![Three falls on a multi-pitch route: a 4 m fall on 10 m of rope, 4 m on 5 m, then 10 m on 5 m with no protection](/files/climbing/fall-factor.svg "The solid line is the rope, the red line is the fall.")

So the height alone says nothing: the first two falls are both 4 m, but the factor of the second one is twice as high. In climbing, the maximum is 2: a fall below the belay, with no protection.

> **Note:** this is a theoretical factor. Friction in the quickdraws keeps part of the rope from stretching: the [actual factor is often higher](https://www.pierre-blanche-escalade.fr/conseils/fiche-s%C3%A9curit%C3%A9-n9-facteur-de-chute-et-force-de-choc) (in French).

## Impact force

This is the force that the rope passes on to the climber when it stops the fall. It depends on the fall factor, the weight of the climber and the rope.

| Factor | Situation | Climber | Belayer | Last piece |
| --: | --- | --: | --: | --: |
| 0.3 | Common at the crag | 2.5 kN | 1.5 kN | 4 kN |
| 0.7 | Start of a pitch | 3 kN | 2 kN | 5 kN |
| 1 | Leaving the belay | 4 kN | 2 kN | 6 kN |
{caption="Measured by [Petzl](https://www.petzl.com/us/en/sport/tech-tips/product-information-and-specifications/forces-at-work-in-a-real-fall/CORDES-chute-efforts_SPO_a77w0000000KywPAAS.html) with two people of 80 kg, a 9.2 mm rope and a GRIGRI 2."}

- The last piece takes the highest force: the force on the climber and the force on the belayer add up.
- The rope slips more through a Reverso than through a GRIGRI. The force on the piece can [drop by 30%](https://www.petzl.com/us/en/sport/tech-tips/product-information-and-specifications/influence-of-the-belay-device/CORDES-chute-influence-appareil_SPO_a77w0000000KywFAAS.html), but the fall is longer and harder to stop.
- The test in the standard is harder, with a [factor of 1.77](https://www.petzl.com/us/en/sport/tech-tips/product-information-and-specifications/what-is-the-impact-force-of-a-rope-/CORDES-force-choc-tableau_SPO_a77w0000000Kyw0AAC.html) and a metal mass. See the values in [Ropes](ropes.md#en-892-types).

## By situation

| Situation | Factor | Notes |
| --- | :-: | --- |
| Top-roping | Close to 0 | Taut rope |
| Top rope solo, rope anchored at the bottom | Well below 1 | The whole rope absorbs |
| Top rope solo, rope anchored at the top | 1 at most | Increases with slack, close to the anchor |
| Rappelling | 1 at most | Close to 0 if the rope stays taut |
| Leading, at the crag | Below 1 | Higher near the ground |
| Leading or lead rope solo, leaving the belay | Up to 2 | Clip a piece as soon as possible |
| Lanyard, above the belay | Up to 2 | See below |
| Via ferrata | Above 5 possible | Lanyard with an energy absorber required |

### On a lanyard

The factor only works for a dynamic rope. A sling hardly stretches: even a short fall creates a huge force.

> **Warning:** DMM broke a 60 cm Dyneema sling, with a knot in it, by dropping [85 kg over 60 cm](https://www.neice.com/2013/10/slings-at-anchors/). This is only a factor 1. Always keep the lanyard taut, and never climb above the belay.

### On a via ferrata

The lanyard slides down the cable to the anchor below: the fall can be much longer than the lanyard. The factor can go above [5 if the anchors are more than 3 m apart](https://www.cas-gruyere.ch/wp-resources-locales/Courses-et-formations/Documentations-techniques/conseils-techniques-via-ferrata.pdf) (in French). A climbing lanyard is not enough.

## Reducing the factor

- Clip a solid first piece right after leaving the belay. It takes the hardest fall.
- Place more protection at the start of a pitch: there is still little rope to absorb the fall.
- Extend the quickdraws when the route is not straight, to limit friction.
- Let the belayer move a little, if the terrain allows it.
