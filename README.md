# Psychologue.fr dans votre assistant IA

Trouvez un psychologue en France, en cabinet, en visio ou par message. Comparez les profils et les horaires disponibles. Si votre assistant prend en charge la liaison de compte, vous pouvez aussi consulter vos échanges et vos tests selon les droits accordés.

[Configurer mon assistant sur Psychologue.fr](https://www.psychologue.fr/agents-ia/) · [Voir des demandes à copier](docs/EXEMPLES.md) · [Consulter les 19 outils](docs/OUTILS.md)

## Ajouter le serveur

1. Dans les réglages de votre assistant, cherchez l’ajout d’un serveur MCP distant personnalisé. Cette option dépend de votre offre et des autorisations de votre organisation.
2. Nommez-le **Psychologue.fr** et collez l’adresse `https://mcp.psychologue.fr/mcp`. Choisissez le transport **Streamable HTTP** si nécessaire.
3. Essayez « Compare trois psychologues disponibles en visio à partir de 18 h, heure de Paris. » La recherche est publique et ne réserve rien.

**Pour réserver ou payer, poursuivez sur Psychologue.fr.** Les liens peuvent présélectionner un créneau. Vous vérifiez vous-même sa disponibilité et le tarif sur le site. La réservation, le déplacement, l’annulation et le paiement ne sont pas ouverts dans le connecteur.

## Ce que vous pouvez demander

| Accès | Possibilités |
|---|---|
| Sans compte | Rechercher et comparer, consulter les tarifs et les règles, découvrir les tests et leurs questions. |
| Premier contact | Créer un compte sans choisir de psychologue ni de mode. Préparer un premier message à un professionnel choisi, avec relecture et accord séparé. |
| Après liaison | Consulter son profil, ses conversations et ses non-lus. Répondre dans une conversation autorisée. |
| Avec l’accord supplémentaire pour les tests et bilans | Passer un test, consulter ses résultats ou préparer un bilan. Tout partage ou envoi demande une confirmation distincte. |

L’ajout du serveur ne donne pas accès à votre espace patient. La liaison concerne les intégrations autorisées de Claude et ChatGPT. Une liaison a été constatée dans Claude. Le parcours complet dans ChatGPT reste à vérifier. Si votre assistant ne propose pas la liaison, utilisez les lectures publiques puis poursuivez dans [votre espace patient](https://patient.psychologue.fr/).

## Vos choix et vos données

Le service s’adresse aux adultes. Un thème suffit pour une recherche. Gardez vos codes de connexion pour vous et saisissez-les uniquement sur le site de Psychologue.fr. Vérifiez le destinataire et le contenu avant de confirmer un envoi. Pour retirer l’accès à votre compte, ouvrez **Mon profil**, sélectionnez **Déconnecter** pour l’assistant concerné puis confirmez.

Consultez la [politique de confidentialité](https://www.psychologue.fr/mentions-legales/#privacy) et celle de votre assistant. Ne publiez aucune information personnelle dans ce dépôt. Psychologue.fr n’est pas un service d’urgence.

## Pour les développeurs

**Version 0.1.0 · Inventaire du 18 décembre 2026.** Le serveur annonce 19 outils sans liaison, dont quatre lectures publiques. Lors des essais avec une liaison simulée, 18 outils restaient annoncés. Seule la création de compte disparaissait. Utilisez `tools/list` dans la session courante pour connaître les schémas disponibles. La présence d’un outil ne garantit pas les droits de l’utiliser.

Ce dépôt contient la documentation publique du service distant. Le code du serveur reste privé. Aucun paquet à installer.

[Description du serveur](server.json) · [Guide du registre](docs/REGISTRE.md) · [Journal](CHANGELOG.md) · [Signaler un problème technique](CONTRIBUTING.md)
