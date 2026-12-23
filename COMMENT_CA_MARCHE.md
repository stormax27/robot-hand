# Comment ça marche

Ce document explique le fonctionnement du blog de suivi. Il est là pour que tu puisses effacer la conversation avec l'assistant sans perdre les explications : tout ce qu'il faut savoir est ici et dans `README.md`.

## 1. Il y a trois endroits distincts

| Endroit | Ce que c'est | Comment tu y accèdes |
|---|---|---|
| **Dossier local** | `D:\projects\main robot\` — les fichiers sources sur ton PC | Explorateur Windows / VS Code |
| **Dépôt GitHub** | Une copie identique en ligne, avec tout l'historique | https://github.com/stormax27/robot-hand |
| **Site publié** | Le résultat **généré** en HTML, visible par tout le monde | https://stormax27.github.io/robot-hand/ |

Point important : **tu ne modifies jamais le site directement**. Tu modifies les fichiers en local, tu les envoies sur GitHub, et GitHub fabrique le site à partir de ces fichiers.

```
Dossier local  ──git add──▶  Zone de préparation
       │                          │
       │                      git commit  (photo de l'état)
       │                          │
       └──────── git push ─────────┘
                    │
                    ▼
            Dépôt GitHub (sources + historique)
                    │  déclenche automatiquement
                    ▼
         GitHub Actions lance Jekyll (la « machine à rendre »)
                    │
                    ▼
        Fichiers HTML générés (_site/, jamais sur ton PC)
                    │
                    ▼
   https://stormax27.github.io/robot-hand/
```

## 2. Le rôle de chaque fichier

| Fichier | Rôle | Visible sur le site ? |
|---|---|---|
| `_config.yml` | Réglages globaux : titre, description, moteur Markdown, fichiers exclus | Non, lu lors de la génération |
| `index.md` | Contenu de la page d'accueil | Oui → `/` |
| `_posts/AAAA-MM-DD-titre.md` | Un article = une séance | Oui → `/AAAA/MM/DD/titre.html` |
| `_templates/modele-seance.md` | Modèle à recopier pour chaque séance | Non (exclu dans `_config.yml`) |
| `_layouts/default.html` | Structure HTML commune + CSS | Non, sert d'enveloppe |
| `_layouts/home.html` | Enveloppe de l'accueil : liste des articles | Non, sert d'enveloppe |
| `_layouts/post.html` | Enveloppe d'un article : titre, date, tags | Non, sert d'enveloppe |
| `images/` | Photos et schémas | Oui, servis tels quels |
| `stl/` | Fichiers imprimables (`stl/index_finger/index_finger_v01.stl`, `stl/paume_v01.stl`…) | Oui, servis tels quels |
| `.github/workflows/deploy-pages.yml` | Recette de publication lancée à chaque `push` | Non |
| `.gitignore` | Fichiers à ne jamais envoyer (`_site/`, caches…) | Non |
| `README.md` | Mode d'emploi rapide | Non (exclu) |
| `COMMENT_CA_MARCHE.md` | Ces explications détaillées | Non (exclu) |

## 3. Comment un article devient une page web

Un article commence par ceci :

```markdown
---
layout: post
title: "Séance 1 — Mise en place du journal"
date: 2026-12-08
tags: [journal, robotique]
---
```

Ce bloc entre les `---` s'appelle le **front matter**. Ce n'est pas du texte affiché : ce sont des **instructions** lues par Jekyll.

- `layout: post` signifie : « enveloppe cet article avec `_layouts/post.html` ».
- `title`, `date`, `tags` sont des variables que le gabarit peut afficher.

La chaîne pour la page d'accueil :

1. Jekyll lit `index.md` et son `layout: home`.
2. `_layouts/home.html` indique `layout: default` → Jekyll prend aussi `_layouts/default.html`.
3. `default.html` contient `{{ content }}` : c'est là que le contenu généré par `home.html` est inséré.
4. `home.html` contient lui aussi `{{ content }}` : c'est là que le texte de `index.md` est inséré. Ensuite, la boucle `{% for post in site.posts %}` liste automatiquement tous les articles avec leur date et leur lien.
5. Résultat : un fichier `index.html` publié à la racine du site.

Pour un article, c'est le même principe avec `post.html` à la place de `home.html`. Le fichier `_site/2026/12/08/seance-1-objectifs.html` est généré **dans GitHub Actions**, pas sur ton PC — c'est pour ça que `_site/` est dans le `.gitignore`.

Le nom du fichier `2026-12-08-seance-1-objectifs.md` donne la date et l'adresse de la page. D'où la règle : **toujours `AAAA-MM-DD-titre.md`**, de préférence sans accent ni espace.

## 4. Les liens entre les fichiers, résumés

```
_config.yml  ──(titre, description)──▶  _layouts/default.html
                                              ▲
index.md ──(layout: home)──▶ _layouts/home.html │
                                              │ (layout: default)
_posts/*.md ──(layout: post)──▶ _layouts/post.html

_posts/*.md ──(listés automatiquement)──▶ _layouts/home.html
images/*.jpg ──(lien {{ site.baseurl }}/images/...)──▶ articles
_templates/ ──(copié à la main)──▶ _posts/
deploy-pages.yml ──(lit tout ça)──▶ site en ligne
```

Jekyll construit tout automatiquement : tu n'as jamais besoin de créer un lien manuellement entre l'accueil et un article. Dès qu'un fichier arrive dans `_posts/`, il apparaît dans la liste.

## 5. Les adresses utiles

- **Site** : https://stormax27.github.io/robot-hand/
- **Premier article** : https://stormax27.github.io/robot-hand/2026/12/08/seance-1-objectifs.html
- **Dépôt (sources)** : https://github.com/stormax27/robot-hand
- **Historique des commits** : https://github.com/stormax27/robot-hand/commits/main
- **État des déploiements** : https://github.com/stormax27/robot-hand/actions
- **Réglages Pages** : https://github.com/stormax27/robot-hand/settings/pages

L'adresse du site suit toujours le modèle `pseudo.github.io/nom-du-depot/`. C'est le nom `robot-hand` qui apparaît dans l'URL.

## 6. Le quotidien, concrètement

Pour écrire la séance suivante :

1. Ouvre le dossier dans VS Code.
2. Copie `_templates/modele-seance.md` vers `_posts/AAAA-MM-DD-seance-NN-titre.md`.
3. Remplis le front matter et les sections. `Ctrl+Shift+V` donne un aperçu Markdown.
4. Dépose tes photos dans `images/AAAA-MM-DD/` et écris dans l'article :
   `![Ma photo]({{ site.baseurl }}/images/AAAA-MM-DD/photo.jpg)`
   (`{{ site.baseurl }}` vaut `/robot-hand` : sans lui, le lien pointe vers la
   racine du domaine et l'image s'affiche en 404. L'aperçu Markdown de VS Code ne
   connaît pas cette variable : les images n'apparaissent pas dans l'aperçu local,
   mais elles apparaissent sur le site publié).
5. Dans le terminal VS Code :

   ```bash
   git add .
   git commit -m "Compte-rendu séance N"
   git push
   ```

6. Va sur https://github.com/stormax27/robot-hand/actions : une tâche apparaît. Quand elle est verte, rafraîchis le site.

**Pourquoi trois commandes ?**
- `git add` : tu désignes les fichiers concernés (zone de préparation).
- `git commit` : tu prends une photo datée de l'état du projet, avec un message.
- `git push` : tu envoies cette photo sur GitHub.

Si tu fais une erreur, rien n'est cassé : chaque commit peut être annulé depuis l'onglet *Commits* de GitHub (bouton *Revert*).

## 7. Les pièges classiques

- Le bloc `---` doit être la **toute première ligne** du fichier, sinon Jekyll ne le reconnaît pas.
- Le nom du fichier doit commencer par `AAAA-MM-DD-`, sinon la date sera mauvaise.
- Pas d'espace ni d'accent dans le nom du fichier (le titre, lui, peut en avoir).
- Ne modifie jamais `_site/` : c'est un résultat, pas une source.
- Si tu écris depuis un autre PC, fais `git pull` avant de commencer.

## 8. Pourquoi GitHub Actions au lieu du build classique

Au départ, le build GitHub Pages « classique » a échoué : le thème `jekyll-theme-minima` n'était plus disponible dans la version de Jekyll utilisée par GitHub. Deux changements ont été faits :

- suppression du thème externe dans `_config.yml` ;
- ajout de gabarits HTML locaux dans `_layouts/` et d'un workflow `.github/workflows/deploy-pages.yml` avec la source Pages réglée sur `workflow`.

Résultat : le site ne dépend d'aucun thème externe et se déploie à chaque `push`.

## 9. Et ensuite ?

- Pour changer l'apparence : modifie `_layouts/default.html` (couleurs, largeur, police) — tout le site en héritera.
- Pour démarrer la robotique : crée `hardware/`, `firmware/` etc. dans le même dépôt, sans rien changer à la publication.
- `index_finger.lyl` est encore sur le disque local, **non versionné** dans Git. Il faudra l'ajouter au dépôt quand la partie robotique commencera.

## 10. Sauvegarde et effacement du contexte

Tes fichiers existent en trois exemplaires : sur ton disque, dans le dépôt GitHub, et sous forme générée sur le site. Effacer la conversation avec l'assistant ne touche à aucun d'entre eux : seules les explications données dans le chat disparaissent — elles sont désormais dans ce fichier.

Après un effacement, pour reprendre : ouvre VS Code dans `D:\projects\main robot\`, lis `README.md` et ce document. La connexion GitHub reste enregistrée sur la machine, inutile de la refaire.
