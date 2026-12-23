---
layout: post
title: "Séance 3 — Impression de l'index"
date: 2026-12-12
tags: [journal, robotique]
---

## 🎯 Objectif

Imprimer le premier doigt (l'index) à partir du fichier STL et voir s'il se
comporte comme prévu : c'est le critère de la phase 1 de la feuille de route.

## 🔧 Ce que j'ai fait

J'ai imprimé le premier exemplaire de l'index depuis `stl/index_finger/index_finger_v01.stl`
et je l'ai assemblé autour d'un clou qui sert d'axe aux articulations. Ce
premier prototype permet déjà de repérer plusieurs points à corriger.

## 🧪 Fonctionnement jusqu'à présent

Le doigt pivote bien autour du clou : le principe choisi au moment de la
modélisation tient en place. La forme et les dimensions correspondent à ce qui
était prévu, et l'impression est propre. Les charnières supportent le mouvement
sans montrer de signe de faiblesse. En revanche, le retour et l'amplitude du
pliage ne sont pas encore bons : c'est l'objet des problèmes ci-dessous.

## ✅ Résultats

Le premier exemplaire est imprimé et monté. Ce qui marche comme on voulait :
l'articulation autour du clou, la forme et les dimensions du doigt, et la
solidité des charnières — plus résistantes que ce à quoi je m'attendais. Je vais
quand même les élargir un peu pour utiliser toute la largeur du doigt.

## ⚠️ Problèmes rencontrés

- **Les élastiques sont à l'intérieur du doigt** : au lieu de le déplier, ils le
  font se plier naturellement. Il faudra les mettre à l'extérieur des charnières.
- **Le doigt ne se plie pas assez** : les phalanges se gênent entre elles.
  Il faudra faire des congés sur les bords intérieurs des phalanges pour lui
  permettre de plus se plier.
- **Le doigt peut se plier vers l'arrière** : une fois les deux problèmes
  ci-dessus réglés, il faudra trouver un moyen de l'empêcher. Une butée
  mécanique est envisageable (phase 3 de la feuille de route), mais les servos
  devraient très bien s'en charger tout seuls.

## ➡️ Prochaine séance

Modifier le CAO : déplacer les points d'accroche des élastiques à l'extérieur
des charnières, ajouter les congés sur les bords intérieurs des phalanges et
élargir les charnières. Puis réimprimer une version 02 et tester à nouveau le
pliage/dépliage.

## 📷 Photos

![Le doigt imprimé posé à plat, les clous servant d'axe aux articulations](<{{ site.baseurl }}/images/2026-12-12/v01_(1).jpeg>)

![Vue de côté du doigt plié : les articulations autour des clous](<{{ site.baseurl }}/images/2026-12-12/v01_(2).jpeg>)

## 📎 Fichiers et photos

- `stl/index_finger/index_finger_v01.stl` : le fichier imprimé (version 01).
