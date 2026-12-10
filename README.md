# Psychologue.fr dans votre assistant IA

Le serveur officiel [Psychologue.fr](https://www.psychologue.fr/) permet à un assistant IA de rechercher un psychologue en France et de consulter les informations du service. Il raccorde les fonctions existantes de Psychologue.fr au protocole MCP (Model Context Protocol).

**Version documentée : 0.1.0, en bêta. État vérifié le 10 décembre 2026.** Le service s'adresse aux adultes. Psychologue.fr n'est pas un dispositif d'urgence.

## Adresse de connexion

| Élément | Valeur |
|---|---|
| Endpoint | `https://mcp.psychologue.fr/mcp` |
| Transport | Streamable HTTP |
| Description du serveur | [server.json](server.json) |

Le serveur en bêta répond à cette adresse en HTTPS. Ajoutez cette URL dans un assistant compatible avec les serveurs MCP distants. La prise en charge et l'affichage dépendent de l'assistant utilisé ; les essais complets avec Claude et ChatGPT restent à confirmer.

La page [Psychologue.fr dans votre IA](https://www.psychologue.fr/agents-ia/) est prévue pour accompagner cette ouverture ; son activation reste à annoncer.

Ce dépôt contient la présentation et la documentation publique. Le code du serveur reste privé. Aucun paquet serveur à installer n'est distribué ici.

## Outils de la version actuelle

| Outil | Ce qu'il permet | Accès |
|---|---|---|
| `chercher_psy` | Rechercher un psychologue par message, en visio ou en cabinet ; obtenir les informations et liens disponibles. | Lecture publique |
| `comment_ca_marche` | Consulter les modes de suivi, les prix, le remboursement, la confidentialité, la qualité et les conditions d'annulation. | Lecture publique |
| `mon_compte` | Lire son profil tel qu'il apparaît dans l'espace patient. | Lecture après liaison et autorisation du compte ; bêta |

La recherche par **message** décrit une offre de suivi : elle n'envoie aucun message. Un lien de réservation dans un résultat ne réserve aucune séance.

`mon_compte` exige que la personne relie son compte à l'assistant. La connexion passe par la page Psychologue.fr, avec l'e-mail puis le code reçu et l'autorisation. Ne transmettez aucun code de connexion dans une conversation ou dans une issue GitHub. Les essais complets de liaison avec Claude et ChatGPT restent à confirmer pendant la bêta.

Consultez les [paramètres et résultats des outils](docs/OUTILS.md) et les [exemples de demandes](docs/EXEMPLES.md). Les prix, créneaux et conditions doivent être lus dans les réponses actuelles du serveur.

## Capacités à venir

Les raccordements aux fonctions existantes de création de compte, de messagerie, de gestion des séances, de paiement et de consultation dédiée des contributions de psychologues sont préparés séparément. **Ils ne sont pas disponibles dans la version décrite ici.** Aucune date de disponibilité n'est annoncée.

Seuls les outils effectivement livrés et annoncés par `tools/list` seront ajoutés à la liste ci-dessus. La version actuelle ne crée aucun compte, n'envoie aucun message, ne réserve, ne déplace ni n'annule de séance et ne déclenche aucun paiement.

## Exemples

- « Trouve un psychologue en visio pour l'anxiété, avec un créneau cette semaine et les prix. »
- « Cherche un psychologue en cabinet à Lyon, dans un rayon de 20 km. »
- « Explique le suivi par message et les informations de remboursement. »
- Après liaison du compte : « Montre mon profil Psychologue.fr. »

## Versions et signalement

Le [journal des versions](CHANGELOG.md) distingue les capacités disponibles et les changements de documentation.

Pour un problème technique ou documentaire, ouvrez une issue dans ce dépôt avec le formulaire prévu. Utilisez un exemple neutre et décrivez le résultat attendu, sans donnée de santé, identité de patient, message privé, code ou jeton. Pour une demande concernant votre compte, utilisez la [page de contact Psychologue.fr](https://www.psychologue.fr/contact/).

Les [consignes de contribution](CONTRIBUTING.md) précisent comment proposer une correction de cette documentation.
