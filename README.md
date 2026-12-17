# Pokémon Series

## Épisodes montés

Les deux épisodes sont en 1080p à 24 images par seconde, avec les voix japonaises et les sous-titres anglais et français incrustés. Les MP4 sont stockés avec Git LFS. Après clonage, exécuter `git lfs pull` si les fichiers vidéo ne sont pas déjà téléchargés.

| Épisode | Durée | Sous-titres modifiables |
|---|---|---|
| [01 · Don’t Touch My Ramen!](Videos/EP01-Ramen/03-Assemblages/EP01-Ramen-V2-EN-FR.mp4) | 1 min 41 | [SRT anglais et français](Videos/EP01-Ramen/06-Sous-titres-EN-FR/EP01-Ramen-V2.en-fr.srt) |
| [02 · Say Cheese!](Videos/EP02-Say-Cheese/03-Assemblage/EP02-Say-Cheese-V2-EN-FR.mp4) | 1 min 46 | [SRT anglais et français](Videos/EP02-Say-Cheese/06-Sous-titres-EN-FR/EP02-Say-Cheese-V2.en-fr.srt) |

Les [fiches des personnages](Images/), les [illustrations](generated_images/) et les [quatre photos de la fête](Videos/EP02-Say-Cheese/02-Photos/) accompagnent les prompts.

## Bible de série · V1.1

- [Bible de série illustrée](docs/Bible-Pokemon-Series-V1.pdf) · 13 pages
- [Version HTML et gabarits de prompt](docs/Bible-Pokemon-Series-V1.html) · pages 11 à 13 pour les prompts, les silhouettes et les contrôles
- [Épisode pilote · Don't Touch My Ramen!](docs/EP01-Ramen/EP01-Ramen-Kling-ZH.md)
- [EP02 · Say Cheese! · prompts chinois et fin corrigée](docs/EP02-Say-Cheese/EP02-Say-Cheese-ZH.md)

Ouvrir chaque prise sur une action dans le décor. Joindre uniquement la fiche de Nao lorsqu’il apparaît à l’image, avec le rôle de référence et sans image de départ. Exclure les planches de poses à l’écran. Pour chaque Pokémon, indiquer les noms chinois et anglais et trois ou quatre signes distinctifs. Dans les scènes de groupe, séparer les réactions si nécessaire. Vérifier les trois premières secondes et chaque retour dans le cadre. Voir le cas de la prise 05 de l’EP02, page 12.

Dans les duels, maintenir la caméra en mouvement et intégrer les encouragements, les cris et les appels d’attaque aux gestes.

---

# Pokemon Fight · Étude antérieure

Les instructions ci-dessous concernent le test Tortank contre Ectoplasma.

Étude de mise en scène d’un duel entre Tortank et Ectoplasma (Gengar) dans un canyon d’automne.

## Préparer le premier plan

1. Ouvrir la [bible autonome](docs/Bible-Tortank-Gengar.html) dans un navigateur. Elle contient les références et le découpage du test de 8 secondes envisagé pour Kling 4.5 Preview.
2. Préparer et valider une character sheet par personnage. Joindre uniquement la fiche de Tortank en premier, puis celle de Gengar. Réutiliser les mêmes fiches pour chaque plan. Les images 002, 017 et 236 restent dans la bible pour le contrôle visuel. Le prompt décrit le style, le décor et la caméra.
3. Choisir le prompt 16:9. [Esquive](prompts/esquive.txt) montre le passage au-dessus du jet. [Contre-attaque](prompts/contre-attaque.txt) ajoute la Ball’Ombre.
4. Vérifier la lisibilité des regards et de la trajectoire de l’eau avant de passer au mouvement. Les deux variantes restent à valider en image.

## Étude du mouvement

Source des extraits et des mesures — vidéo de Didou, « This is going to be the most awesome Pokémon battle you’ve ever seen », fournie pour étude. Les temps proviennent du MP4 à 30 i/s. Les images du ZIP sont espacées d’environ 0,5 s.

![Planche annotée des esquives, contacts et changements de valeur](docs/Didou-timings.jpg)

Les fichiers source complets et les décodages temporaires sont exclus du suivi Git.


## Direction de l’animation et raccords

La [bible, sections 09 à 14](docs/Bible-Tortank-Gengar.html#direction) détaille les mouvements, la caméra, les réactions du décor et le son. Conserver les deux fiches validées et remplir la [fiche de raccord](docs/Bible-Tortank-Gengar.html#continuite) pour chaque prise retenue.
