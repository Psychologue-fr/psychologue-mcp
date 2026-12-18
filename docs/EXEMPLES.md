# Exemples de demandes

[Configurer mon assistant](https://www.psychologue.fr/agents-ia/) · [Détail des outils et des autorisations](OUTILS.md)

## Rechercher sans compte

**En visio** — « Trouve jusqu’à trois psychologues pour l’anxiété à partir de 18 h, heure de Paris, pour 50 € maximum par séance. Si personne ne convient, demande-moi avant d’élargir. »

```json
{"mode":"visio","theme":"anxiété","heure_debut":"18:00","fuseau_horaire":"Europe/Paris","prix_max_seance_euros":50,"strict":true,"nombre_max":3}
```

**La nuit** — « Cherche une visio entre minuit et 5 h 59, heure de Paris. Montre-moi le jour et l’heure de chaque séance. »

```json
{"mode":"visio","heure_debut":"00:00","heure_fin":"05:59","fuseau_horaire":"Europe/Paris"}
```

Pour « vendredi soir ou dans la nuit de vendredi à samedi », demandez les créneaux du vendredi jusqu’à 23 h 59, puis ceux du samedi à partir de minuit. Gardez le même budget et le même fuseau.

**En cabinet** — « Compare les cabinets à Lyon dans un rayon de 20 km pour un burn-out. Indique la distance, la note et le nombre d’avis quand ils sont disponibles. »

```json
{"mode":"cabinet","ville":"Lyon","theme":"burn-out","rayon_km":20}
```

Les trois exemples utilisent `chercher_psy`. Pour le cabinet, l’assistant présente jusqu’à cinq profils de l’équipe en visio, puis jusqu’à cinq cabinets. Le suivi par messages peut être proposé par certains de ces mêmes professionnels.

**Par message** — « Quels psychologues proposent le suivi par message ? Explique les prix et les possibilités de remboursement. »

La première demande utilise `chercher_psy`, la seconde `comment_ca_marche`.

```json
{"mode":"message","nombre_max":3}
```

```json
{"sujets":["prix","remboursement"]}
```

## Préparer une action

- **Inscription** — « Je veux créer un compte seul. Explique-moi les conditions à accepter. Je choisirai mon psychologue plus tard. »
- **Premier contact** — « Aide-moi à rédiger un premier message. Montre-moi le brouillon et le destinataire. N’envoie rien avant mon accord. » Avec un compte relié, choisissez le professionnel. Avec une référence obtenue à l’inscription, vérifiez votre téléphone avant la demande. Le SMS seul ne transmet rien. Consultez votre messagerie avant toute nouvelle tentative.
- **Tests publics** — « Quels questionnaires existent ? Montre-moi les questions de celui que je choisirai, sans commencer de test. »

## Après liaison du compte

- **Messages** — « Montre-moi les conversations avec des messages non lus. Je choisirai laquelle ouvrir. »
- **Tests** — « Affiche mes tests terminés avec les résultats tels que le site les présente. Ne les partage pas. »
- **Bilan** — « Montre-moi le bilan et aide-moi à relire mes réponses. Ne les transmets pas. »

Si la réponse disparaît après une demande confirmée, précisez votre intention. Par exemple, « Retrouve ma tentative en cours sans en créer une nouvelle. » Voir [la reprise après interruption](OUTILS.md#reprendre-après-une-interruption).

Les tests personnels et bilans demandent une autorisation supplémentaire. Une demande de lecture ne donne jamais l’autorisation d’envoyer un message, un résultat ou un bilan.
