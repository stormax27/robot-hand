---
layout: post
title: "Séance 6 — Préparation mécanique de la phase 2"
date: 2026-12-22
tags: [journal, robotique]
---

## 🎯 Objectif

Phase 2 côté mécanique commencée : guider le câble à l'intérieur du doigt,
ajouter l'articulation entre le doigt et la paume, et disposer d'une paume de
test pour pouvoir caler le servo.

## 🔧 Ce que j'ai fait

- **Un guide pour le fil à l'intérieur du doigt**, intégré à la version 04 de
  l'index, pour maintenir le câble du servo le long du doigt.
- **La version 04 de l'index** : une articulation supplémentaire à la base du
  doigt, pour l'articuler par rapport à la paume.
- **Une version rudimentaire de la paume (v01)** : juste assez pour caler le
  servo et articuler le doigt, sans chercher à faire la paume finale de la main.
- **Passage au fil nylon** : terminé le fil à coudre fragile qui s'use et les
  nœuds interminables ; un fil en nylon noué autour d'une perle remplace tout
  et est plus efficace dans tous les domaines (plus pratique, plus solide, moins
  visible, et la perle fait gagner du temps).

J'ai imprimé ces modèles et vérifié la partie mécanique uniquement. Je n'ai
fait aucun test avec le servo pour l'instant, ça viendra probablement dans la
prochaine séance.

## ✅ Résultats

Les fichiers STL sont prêts et la partie mécanique est imprimée et montée :

- la v04 ajoute le guidage du fil et l'articulation vers la paume par rapport à
  la v03 ;
- la paume v01 remplit son rôle de support de test pour le servo et le doigt,
  même si elle n'est pas esthétiquement terminée et qu'elle reste encore à
  optimiser.

## ⚠️ Problèmes rencontrés

Pas encore de test fonctionnel avec le servo : pas d'ouverture ni de fermeture
sur commande pour l'instant. Le guidage du fil et la nouvelle articulation
restent à valider en conditions réelles de traction. Le servo déjà disponible
ne sera pas forcément celui qu'on gardera jusqu'à la fin du projet : il faudra
mesurer l'effort de pliage pour arrêter le choix définitif.

La paume v01 est volontairement minimale et sera à reprendre lors de la phase 5
(la main). J'aurais pu être plus optimisé au moment de l'impression pour réduire
les supports inutiles et utiliser cet espace pour renforcer la paume. Le crochet
pour l'élastique n'est pas bien aligné.

## ➡️ Prochaine séance

Installer le servo disponible sur la paume v01, attacher le câble au bout du
doigt et faire les premiers cycles d'ouverture et de fermeture. Mesurer au
passage l'effort nécessaire au pliage pour arrêter le choix du servo définitif.
Le critère de sortie de la phase 2 reste une vingtaine de cycles sans se
dérégler.

## 📎 Fichiers et photos

- `stl/index_finger/index_finger_v04.stl` : la v04 de l'index, avec le guide du
  fil et l'articulation vers la paume.
- `stl/paume_v01.stl` : la paume rudimentaire de test, pour caler le servo.
