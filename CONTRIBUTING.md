# Contribuer à la documentation

Ce dépôt accueille les corrections de présentation, de documentation et les signalements concernant le serveur MCP Psychologue.fr. Le code serveur est privé et n'est pas distribué ici.

Pour proposer une correction, ouvrez une issue ou une demande de modification limitée aux fichiers de documentation. Précisez l'outil concerné et le comportement constaté, avec un exemple neutre. N'ajoutez jamais de donnée de santé, identité de patient, conversation privée, mot de passe, code de connexion ou jeton.

Une capacité ne doit être annoncée disponible qu'après sa livraison et sa vérification dans `tools/list`. Lorsqu'un outil évolue, actualisez ensemble le README, sa fiche dans `docs/OUTILS.md`, les exemples concernés et le journal. Ne recopiez pas de prix, de créneaux ou de règles métier susceptibles de changer : utilisez les réponses du service.

Le fichier [server.json](server.json) utilise le [format de description du registre MCP](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/generic-server-json.md) et son [schéma daté](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json). Il décrit une connexion distante, sans paquet à publier. Sa présence dans ce dépôt ne signifie pas que le serveur est inscrit au registre. Le [guide du registre](docs/REGISTRE.md) précise les champs partagés avec le site, la validation et la publication après autorisation. Ne joindre aucune clé, preuve de production ou sortie d'authentification à une contribution.

Pour un problème de compte ou un signalement nécessitant des informations confidentielles, utilisez la [page de contact Psychologue.fr](https://www.psychologue.fr/contact/) au lieu d'une issue publique.
