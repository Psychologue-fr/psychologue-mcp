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

La réponse contient les critères reconnus, les résultats et les remarques. Selon le mode et les données disponibles, elle fournit les prix, avis, diplômes, langues, créneaux ou coordonnées et liens de fiche. Pour l'équipe, elle peut inclure les contributions publiées sur le thème reconnu, avec leur contenu et le lien de l'article. Une recherche en cabinet peut aussi proposer une alternative en ligne. Les informations absentes ou indisponibles ne doivent pas être inventées.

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

Sans compte relié et autorisé, l'accès est refusé et l'assistant est invité à proposer la liaison du compte. L'outil est déployé en bêta ; les essais complets avec un compte relié dans Claude et ChatGPT restent à confirmer. Il ne lit aucune conversation et n'effectue aucune action de séance ou de paiement.

## `creer_compte`

Action disponible en bêta pour une personne sans compte existant : ouvrir son compte et choisir un psychologue de l'équipe renvoyé par `chercher_psy`, en mode `message` ou `visio`. La personne doit demander l'action explicitement, confirmer sa majorité et accepter les conditions générales et le traitement de ses données de santé. L'assistant ne fait jamais ces déclarations à sa place. L'outil n'exige pas de compte OAuth préalablement relié.

| Paramètre | Type | Usage |
|---|---|---|
| `email` | chaîne obligatoire | Adresse personnelle durable, 254 caractères au plus ; le code de connexion y est envoyé |
| `psy_id` | entier obligatoire | Identifiant positif d'un psychologue de l'équipe obtenu par la recherche |
| `mode` | chaîne obligatoire | `message` ou `visio` |
| `personne_majeure` | booléen obligatoire | Déclaration de majorité de la personne |
| `demande_par_la_personne` | booléen obligatoire | Demande explicite de la personne |
| `conditions_acceptees` | booléen obligatoire | Acceptation par la personne des conditions et du traitement de ses données de santé |
| `agent` | chaîne obligatoire | `claude`, `chatgpt`, `gemini`, `mistral`, `perplexity`, `copilot` ou `autre` |

Les trois déclarations doivent être vraies pour poursuivre. La réponse fournit `reference_contact`, valable 24 heures pour le premier message, et `suite`, à expliquer à la personne. Un appel répété ne crée pas de second compte. Si un compte existe déjà, l'outil ne le modifie pas : la personne poursuit dans son espace patient. Ne publiez ni l'e-mail ni la référence.

## `ecrire_au_psy`

Action disponible en bêta pour déposer le **premier message** après `creer_compte`. Elle ne lit pas une conversation et ne poursuit pas un échange existant. L'outil n'exige pas de liaison OAuth ; il utilise la référence de contact créée à l'étape précédente.

| Paramètre | Type | Usage |
|---|---|---|
| `reference_contact` | chaîne obligatoire | Référence renvoyée par `creer_compte`, valable 24 heures, 200 caractères au plus |
| `resume` | chaîne obligatoire | Au moins 35 mots, 4 000 caractères au plus, à la première personne, relu et validé par la personne ; sans diagnostic ni information qu'elle n'a pas validée |
| `personne_majeure`, `demande_par_la_personne`, `conditions_acceptees` | booléens obligatoires | Les mêmes déclarations explicites de la personne que pour `creer_compte` |
| `agent` | chaîne obligatoire | Le même choix d'assistants que pour `creer_compte` |

La réponse confirme `message: "enregistre"` et indique la suite. Le message porte la mention « Résumé préparé par l'assistant IA du patient » et reste dans la messagerie sécurisée. Il n'est remis au psychologue qu'après vérification du téléphone par SMS et choix de la formule dans l'espace patient. Un appel répété ne crée pas de second message. Ne publiez ni le résumé ni la référence. Aucun de ces outils ne réserve une séance ou ne déclenche un paiement.
