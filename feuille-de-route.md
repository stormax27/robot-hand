---
layout: default
title: "Feuille de route"
---

# Feuille de route

Cette page fixe le fil conducteur du projet **main robot**. Chaque phase se termine par un critère concret : on ne passe à la suivante que lorsqu'il est rempli. Les [comptes-rendus]({{ site.baseurl }}/) racontent comment on y est arrivé.

## Phase 1 — Le doigt pilote

**Statut : terminée**

- **Objectif** : concevoir un premier doigt (l'index) et vérifier qu'il est mécaniquement fonctionnel.
- **Actions** : modélisation, test de l'articulation autour du clou, choix de l'élastique de retour, impression et assemblage.
- **Critère de sortie** : le doigt plie et revient de façon répétable, et le CAO est figé.
- **Résultat** : la version 03 plie et revient de façon répétable (voir la [séance 5]({{ site.baseurl }}/2026/12/12/seance-5-v03-fonctionnelle.html)).

## Phase 2 — Le doigt commandable

**Statut : en cours — modélisation et essais mécaniques**

- **Objectif** : rendre le doigt pilotable par un servo.
- **Actions** : guider le câble à l'intérieur du doigt, ajouter l'articulation entre le doigt et la paume, prévoir une paume de test pour caler le servo ; installer le servo déjà disponible pour les premiers essais, attacher le câble au bout du doigt, régler le retour par élastique, faire les premiers cycles d'ouverture et de fermeture, puis choisir le servo définitif d'après la force mesurée (voir la [séance 6]({{ site.baseurl }}/2026/12/22/seance-6-preparation-phase-2.html)).
- **Critère de sortie** : le doigt s'ouvre et se ferme sur commande, une vingtaine de cycles sans se dérégler.

## Phase 3 — Fiabilité et position

**Statut : à venir**

- **Objectif** : savoir où est le doigt et vérifier que la solution tient dans le temps.
- **Actions** : tests de vie sur des centaines de cycles, surveillance de l'usure du clou, de l'élastique et du câble, ajout de butées mécaniques puis d'un capteur de position si nécessaire.
- **Point de décision** : un servo par doigt, ou un système de tendons centralisé avec un seul moteur ?
- **Critère de sortie** : même commande = même angle, plusieurs fois de suite.

## Phase 4 — Deux doigts identiques

**Statut : à venir**

- **Objectif** : vérifier que le CAO est reproductible.
- **Actions** : imprimer et monter un deuxième exemplaire de l'index.
- **Critère de sortie** : les deux doigts se comportent pareil.

## Phase 5 — La main

**Statut : à venir**

- **Objectif** : passer du doigt isolé à une main complète.
- **Actions** : réutiliser la géométrie de l'index pour les trois autres doigts, dessiner le pouce avec son axe d'opposition, concevoir la paume qui porte les doigts, les servos, les câbles et les élastiques.
- **Critère de sortie** : cinq doigts montés sur une paume, chacun commandable.

## Phase 6 — Préhension

**Statut : à venir**

- **Objectif** : faire attraper des objets à la main.
- **Actions** : électronique (microcontrôleur, driver de servos, alimentation), mouvements de base (ouvrir, fermer, pince), essais sur des objets réels, pulpes souples si ça glisse.
- **Critère de sortie** : la main attrape un objet simple de façon répétable.
