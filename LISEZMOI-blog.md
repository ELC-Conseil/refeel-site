# Écrire un article de blog

Les articles sont dans le dossier `_posts`. Pour en ajouter un :

1. Crée un fichier `_posts/AAAA-MM-JJ-titre-court.md` (par exemple `_posts/2026-12-01-dormir-et-humeur.md`).
   La date du nom de fichier est la date de publication, le titre court devient l'adresse : getrefeel.app/blog/dormir-et-humeur/
2. Commence le fichier par ces lignes :

```
---
title: "Le titre de l'article"
description: "Une ou deux phrases qui résument l'article (affichées dans la liste et dans l'aperçu de partage)."
image: /img/pose-reflexion.webp
teinte: bleu
---
```

   L'image de la carte est la mascotte (`image`) posée sur un fond doux (`teinte` : peche, vert, lavande, bleu ou jaune).
   Poses disponibles dans `img/` : pose-accueil, pose-calme, pose-decouverte, pose-journal, pose-lecture, pose-parametres, pose-reflexion, pose-stats, serenite.
   Convention du blog : chaque article a une couverture « mascotte + objet » : la mascotte d'un côté, un objet qui résume l'article de l'autre (galets pour le stress, roue pour les émotions…), sur le fond de sa teinte. Le côté alterne d'un article à l'autre.
   Format 2100 x 800 px, mascotte et objet regroupés au centre (les cartes du blog recadrent en 16:9). Dépose-la dans `img/blog/` et ajoute la ligne `couverture: /img/blog/mon-article-couverture.webp`.

3. Écris le texte en dessous, en Markdown :
   - `## Intertitre` pour un intertitre
   - `**gras**`, `*italique*`
   - `- ` en début de ligne pour une liste, `1. ` pour une liste numérotée
   - `> ` en début de ligne pour une citation mise en avant
   - `[texte du lien](https://adresse)` pour un lien

L'article apparaît automatiquement sur la page Blog, sur l'accueil (le plus récent) et dans le flux RSS, une ou deux minutes après l'enregistrement sur GitHub.

## Envoyer un texte à Claude pour l'intégrer

Un fichier Word suffit. La charte complète du site est dans le document « Charte graphique du site Refeel » du projet.

- Tout en haut, avant le titre : `[TITLE] titre pour Google` (60 caractères maximum) et `[DESCRIPTION] résumé affiché dans Google` (120 à 155 caractères). S'ils manquent, Claude en propose.
- Style **Titre 1** pour le titre de la page (un seul), **Titre 2** et **Titre 3** pour les intertitres.
- Étiquettes entre crochets, seules sur leur ligne : `[BOUTON] texte → adresse`, `[BOUTON APP STORE]`, `[CITATION]`, `[ENCADRÉ]`, `[GRATUIT]`, `[PREMIUM]`, `[LÉGENDE] texte sous l'image`, `[Claude : …]` pour une capture d'écran ou une consigne qui n'apparaît pas sur le site.

## Texte alternatif des images (alt)

Chaque capture d'écran ajoutée au site reçoit un texte alternatif (`alt`), rédigé par Claude sans qu'on ait à le fournir : une phrase de 80 à 125 caractères qui décrit précisément ce que montre l'écran, en reprenant naturellement les mots de la page. Pas de liste de mots-clés. Les images décoratives (mascotte, fond animé) gardent un `alt=""` vide.

Dans un article en Markdown : `![Description précise de la capture](/img/blog/ma-capture.webp)`
