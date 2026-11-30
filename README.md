# Assistant accessibilité réseaux sociaux

Page web qui vérifie une publication Instagram ou Facebook avant sa mise en ligne et dit quoi corriger.

**Ouvrir l'outil :** https://tahitiancoverlandia.github.io/assistant-accessibilite/

## Les 4 bonnes pratiques vérifiées

1. **Texte alternatif ou deuxième lecture** : chaque visuel est décrit en texte (pour une vidéo, la légende décrit ce qu'on voit).
2. **Texte structuré** : légende découpée, première ligne qui sert de titre, listes avec des tirets, pas de police « fantaisie ».
3. **Contrastes suffisants** : au moins 4,5:1 entre le texte et son fond.
4. **Liens explicites** : le lien dit où il mène, jamais « cliquez ici ».

## Utilisation (aucun compte nécessaire)

1. Glisser le visuel (image, carrousel ou vidéo).
2. Coller la légende.
3. Écrire la description de l'image (texte alternatif).

Le résultat s'affiche à droite : une ligne par bonne pratique (**conforme**, **à vérifier**, **à corriger**), puis le détail avec la marche à suivre.

Dès qu'une image est déposée, la **lecture automatique des textes** se lance (gratuite, dans le navigateur) : elle lit les textes du visuel et mesure leur contraste.

## Analyse complète par Claude (incluse)

Dès qu'une image est déposée, l'outil l'envoie aussi à Claude (Anthropic), qui propose une description pour chaque image, vérifie celle qui a été saisie et repère les textes pour mesurer leurs contrastes. **Aucune clé ni aucun compte à créer** : l'analyse passe par un petit relais qui garde la clé du propriétaire de l'outil, avec un plafond de dépenses.

Il reste possible de choisir un autre service (Gemini, ChatGPT ou Claude avec sa propre clé) dans « Analyse complète par Claude ».

## Confidentialité

La lecture automatique des textes se fait dans le navigateur. Avec l'analyse par Claude, les images et la légende sont envoyées à Anthropic, qui ne les utilise pas pour entraîner ses modèles. Un seul fichier, `index.html`.
