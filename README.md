# Journal de la main robot

Blog de suivi des séances de travail, écrit en Markdown et publié avec GitHub Pages (Jekyll). Le site est généré automatiquement à chaque `push` sur la branche `main`.

👉 **Tu découvres le projet ?** Lis [`COMMENT_CA_MARCHE.md`](COMMENT_CA_MARCHE.md) : il explique en détail comment tout fonctionne et reste disponible même si tu effaces la conversation avec l'assistant.

## Écrire un nouveau rapport

1. Copier `_templates/modele-seance.md` vers `_posts/AAAA-MM-DD-seance-NN-titre.md`
   (ex. `2026-12-09-seance-2-materiel.md`).
2. Remplacer le titre, la date et remplir les sections.
3. Déposer les photos dans `images/AAAA-MM-DD/` et les référencer dans l'article :
   `![Légende]({{ site.baseurl }}/images/2026-12-08/photo.jpg)`.
4. Enregistrer et publier :

```bash
git add .
git commit -m "Compte-rendu séance 2"
git push
```

Le site est mis à jour en une minute environ. Pour prévisualiser sans publier, l'aperçu Markdown de VS Code suffit.

## Structure

- `_posts/` : les articles, un fichier par séance.
- `_templates/` : le modèle à copier pour chaque nouveau rapport.
- `images/` : les photos et schémas, classés par date.
- `stl/` : les fichiers imprimables (`stl/index_finger/` pour les versions de l'index, `stl/paume_v01.stl` pour la paume de test).
- `_config.yml` : titre et thème du site.

## Publication

Le site est publié à l'adresse **https://stormax27.github.io/robot-hand/**.

La publication est automatisée par `.github/workflows/deploy-pages.yml` : à chaque `push` sur `main`, GitHub Actions construit le site et le déploie via GitHub Pages. Aucune manipulation manuelle n'est nécessaire.

Les gabarits HTML du site se trouvent dans `_layouts/` (aucun thème externe à installer).

## Notes

Les fichiers de robotique (`hardware/`, `firmware/`) et le fichier `index_finger.lyl` seront ajoutés plus tard, quand la partie robotique démarrera.
