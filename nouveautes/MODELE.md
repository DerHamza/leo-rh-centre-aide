# Modèle d'une note de version

La note du 30 novembre 2026 (`notes/2026-11-30.md`) sert de modèle : partez d'elle
pour chaque nouvelle note. Ce fichier est hors du dossier `notes/` : il n'est pas publié.

## Le ton : pédagogue

On écrit pour un collaborateur qui n'a jamais vu la fonctionnalité.

- **Dire pourquoi avant de dire quoi** : chaque rubrique s'ouvre sur un court paragraphe
  qui décrit le problème réglé, en langage courant (« Jusqu'ici, il fallait… Désormais… »).
- **Dire où cliquer** : le chemin complet, dans l'ordre (« Ouvrez l'Espace Collaborateur,
  puis votre fiche. Cliquez sur l'onglet… »), avec les libellés exacts de l'écran entre « ».
- **Donner un exemple concret** : une question type, un chiffre (« 20 utilisateurs actifs = 10 Go »).
- **Expliquer les mots** : un terme technique est défini la première fois (« un chatbot :
  un assistant à qui vous écrivez comme à un collègue »).
- **Séparer selon le lecteur** : ce qui concerne tout le monde, puis « Pour les administrateurs ».
- **Signaler une option payante** dans le titre de la rubrique et en gras, avec la marche à
  suivre pour l'activer.
- Phrases courtes, vouvoiement, pas de jargon (pas de « permission RLS », « bucket », « migration »).

## La structure

```
---
titre: Trois nouveautés au plus, séparées par des virgules
resume: Une phrase, montrée dans la liste et dans le menu du lion de l'application.
modules: Module 1, Module 2
---
Une phrase d'introduction : ce que la version apporte et comment la note est organisée.

## Nom de la rubrique (option payante, si c'est le cas)

Paragraphe « pourquoi » : le problème d'avant, ce qui change.

### Comment faire

- Première action, avec les libellés de l'écran.
- Action suivante.

Ce qui se passe ensuite, en une ou deux phrases.

### Bon à savoir

- Une limite, un cas particulier, ce qui a changé de place.
```

Autres sous-titres possibles selon le sujet : « Comment ça marche », « Ce que vous pouvez faire »,
« Suivre votre demande », « Pour les administrateurs ».

## Contraintes du générateur

`outils/publier-nouveautes.mjs` comprend : titres `##` et `###`, listes à un seul niveau `- `,
paragraphes, `**gras**`, `*italique*` et `[lien](url)`. Pas de liste imbriquée ni numérotée,
pas de tableau, pas d'image.
