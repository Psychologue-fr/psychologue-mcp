# Exemples de demandes

Ces exemples correspondent aux trois outils de la version 0.1.0 en bêta. Les arguments sont illustratifs ; aucun résultat, prix, créneau ou profil personnel n'est figé ici.

## Rechercher une séance en visio

« Trouve un psychologue en visio pour l'anxiété, avec un créneau cette semaine. Donne les prix et les liens disponibles. »

Outil : `chercher_psy`.

```json
{"mode":"visio","theme":"anxiété","creneau_sous_jours":7,"nombre_max":3}
```

L'assistant présente les résultats effectivement renvoyés. La recherche ne réserve pas de séance.

## Rechercher en cabinet

« Cherche un psychologue en cabinet à Lyon, dans un rayon de 20 km. »

Outil : `chercher_psy`.

```json
{"mode":"cabinet","ville":"Lyon","rayon_km":20,"nombre_max":5}
```

L'assistant distingue les résultats en cabinet de l'éventuelle alternative en ligne et reprend les remarques du serveur.

## Découvrir le suivi par message

« Quels psychologues proposent le suivi par message ? Explique aussi les prix et les informations de remboursement. »

Outils : `chercher_psy`, puis `comment_ca_marche`.

```json
{"mode":"message","nombre_max":3}
```

```json
{"sujets":["modes","prix","remboursement"]}
```

L'assistant décrit l'offre. Aucun message n'est envoyé à un psychologue.

## Consulter son profil après liaison

« Montre mon profil Psychologue.fr. »

Outil : `mon_compte`, arguments `{}`. La personne doit avoir relié et autorisé son compte. Si la liaison est demandée, elle se fait sur la page de connexion Psychologue.fr. Cette lecture peut afficher des données personnelles dans l'assistant ; ne les publiez pas.

## Une demande qui dépasse la version actuelle

« Réserve cette séance et paie-la » ou « Envoie ce message à mon psychologue » ne correspond à aucun outil d'action disponible dans cette version. L'assistant doit expliquer cette limite et proposer le lien disponible pour poursuivre sur Psychologue.fr, sans annoncer une action accomplie.
