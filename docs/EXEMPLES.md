# Exemples de demandes

Ces exemples correspondent aux cinq outils de la version 0.1.0 en bêta. Les arguments sont illustratifs ; aucun résultat, prix, créneau ou profil personnel n'est figé ici.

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

## Ouvrir son compte et préparer son premier message

« Je souhaite créer mon compte avec ce psychologue et lui transmettre un résumé que j'aurai relu. »

L'assistant explique les conditions et recueille les déclarations de la personne avant `creer_compte`. Après réception de `reference_contact`, il prépare avec elle un résumé d'au moins 35 mots, le lui fait relire et valider, puis appelle `ecrire_au_psy`. Les [paramètres obligatoires](OUTILS.md) précisent les déclarations attendues ; aucun consentement ne doit être déduit de cet exemple.

L'assistant explique la réponse `suite` : la personne se connecte à l'espace patient, vérifie son téléphone par SMS et choisit sa formule. Il décrit le premier message comme enregistré, sans annoncer qu'il est déjà remis au psychologue. Les données réelles ne doivent pas être recopiées dans une issue publique.

## Une demande qui dépasse la version actuelle

« Réserve cette séance et paie-la », « Lis ma conversation » ou « Réponds dans mon échange existant » ne correspond à aucun outil disponible dans cette version. L'assistant doit expliquer cette limite et proposer le lien disponible pour poursuivre sur Psychologue.fr, sans annoncer une action accomplie.
