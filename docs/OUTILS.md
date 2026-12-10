# Outils MCP documentés

Version 0.1.0 en bêta, inventaire vérifié le 10 décembre 2026. La méthode MCP `tools/list` annonce les outils et leurs schémas ; un outil absent de cette liste ne doit pas être présenté comme disponible. Les exemples ci-dessous montrent les arguments d'un appel, sans donnée réelle de patient.

## `chercher_psy`

Lecture publique. Recherche dans les offres par message ou en visio de l'équipe Psychologue.fr, ou dans l'annuaire pour une recherche en cabinet.

| Paramètre | Type | Usage |
|---|---|---|
| `mode` | chaîne obligatoire | `message`, `visio` ou `cabinet` |
| `ville` | chaîne | Ville en France, obligatoire pour `cabinet` ; ignorée pour `message` et `visio` |
| `theme` | chaîne | Quelques mots, par exemple `anxiété` ; aucun récit personnel |
| `langue` | chaîne | Langue souhaitée ; les psychologues qui l'indiquent passent en premier |
| `prix_max_seance_euros` | entier | Prix maximal d'une séance en visio, en euros |
| `creneau_sous_jours` | entier | Créneau disponible sous ce nombre de jours, de 1 à 14 |
| `delai_reponse_max_heures` | entier | Délai de réponse constaté maximal, pour message ou visio |
| `nombre_max` | entier | Nombre maximal de résultats, de 1 à 10 ; 5 par défaut |
| `rayon_km` | entier | Rayon de recherche en cabinet, de 1 à 70 km ; 70 par défaut |

```json
{
  "mode": "visio",
  "theme": "anxiété",
  "creneau_sous_jours": 7,
  "nombre_max": 3
}
```

La réponse contient les critères reconnus, les résultats et les remarques. Selon le mode et les données disponibles, elle fournit les prix, avis, diplômes, langues, créneaux ou coordonnées et liens de fiche. Une recherche en cabinet peut aussi proposer une alternative en ligne. Les informations absentes ou indisponibles ne doivent pas être inventées.

La langue est une préférence de classement, sans garantie que chaque résultat parle cette langue. Les disponibilités sont susceptibles de changer ; l'assistant doit reprendre celles renvoyées au moment de la demande, à l'heure de Paris. Les liens permettent de poursuivre sur Psychologue.fr ; cet outil ne réalise aucune réservation et n'envoie aucun message.

## `comment_ca_marche`

Lecture publique. Le paramètre facultatif `sujets` est une liste parmi `modes`, `prix`, `remboursement`, `securite`, `qualite`, `annulation`, `urgence`. Sans paramètre, tous les sujets sont demandés.

```json
{
  "sujets": ["modes", "prix", "remboursement"]
}
```

La réponse fournit les informations demandées et les remarques éventuelles. Les prix et conditions proviennent du service au moment de la consultation. Lire un prix ne souscrit aucune offre et ne déclenche aucun paiement. Cet outil informe sur l'annulation ; il n'annule pas de séance.

## `mon_compte`

Lecture du profil de la personne qui a relié son compte à l'assistant. Aucun paramètre :

```json
{}
```

La réponse contient `profil`, tel qu'il est affiché dans l'espace patient. Il peut inclure des coordonnées et des réglages personnels. Ne copiez pas cette réponse dans une issue publique. L'outil ne modifie pas le profil et ne donne aucun accès au compte d'une autre personne.

Sans compte relié et autorisé, l'accès est refusé et l'assistant est invité à proposer la liaison du compte. L'outil est déployé en bêta ; les essais complets avec un compte relié dans Claude et ChatGPT restent à confirmer. Il ne rend pas disponibles les futures actions de messagerie, de séance ou de paiement.
