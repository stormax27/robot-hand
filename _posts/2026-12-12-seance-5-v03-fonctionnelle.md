---
layout: post
title: "Séance 5 — La v03 de l'index fonctionne"
date: 2026-12-12
tags: [journal, robotique]
highlight: true
---

**Petite victoire :** après trois itérations, le doigt pilote fonctionne. La
phase 1 est terminée.

## 🎯 Objectif

Corriger les derniers défauts de la v02 et obtenir un doigt qui plie et revient
de façon répétable : c'est le critère de sortie de la phase 1.

## 🔧 Ce que j'ai fait

J'ai imprimé la version 03 de l'index avec :
- des butées mécaniques intégrées pour bloquer le repli vers l'arrière ;
- les chanfreins repartant de l'axe de l'articulation ;
- les crochets écartés pour faciliter le passage du fil et faire se refermer
  l'articulation proche de la paume en premier.

## 🧪 Fonctionnement

Les deux articulations s'étendent maintenant ensemble, sans qu'une prenne
l'avance sur l'autre. Le doigt ne se replie plus vers l'arrière.

## ✅ Résultats

C'est la première étape franchie du projet : tout ce qui a été corrigé
fonctionne.
- les butées mécaniques empêchent le doigt de se replier vers l'arrière ;
- les chanfreins depuis l'axe donnent une amplitude de pliage suffisante ;
- les crochets écartés rendent le fil plus pratique et l'articulation proche de
  la paume se referme en premier ;
- l'extension est régulière des deux côtés.

Le critère de la phase 1 est rempli : le doigt plie et revient de façon
répétable.

## ➡️ Prochaine séance

On ne peut pas encore démarrer la phase 2 : le servo n'est pas là. En attendant,
continuer les essais de pliage/dépliage pour vérifier que ça tient dans le temps.

## 📷 Photos

![La v03 posée à plat : les crochets écartés et les articulations avec butées](<{{ site.baseurl }}/images/2026-12-12/v03_(1).jpeg>)

![Vue de dessus de la v03 : les élastiques extérieurs et les deux articulations](<{{ site.baseurl }}/images/2026-12-12/v03_(2).jpeg>)

## 📎 Fichiers et photos

- `stl/index_finger/index_finger_v03.stl` : la version qui fonctionne.
