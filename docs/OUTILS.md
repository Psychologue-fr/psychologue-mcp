# Les outils de Psychologue.fr

Inventaire du 18 décembre 2026 pour la version 0.1.0. Les 19 noms ci-dessous proviennent de `tools/list` sans liaison. Dans les essais avec liaison simulée, 18 outils restent annoncés. Seul `creer_compte` disparaît. La liaison a été observée dans Claude. Le parcours complet dans ChatGPT reste à confirmer. Le serveur vérifie les droits à chaque demande. Les schémas de la session précisent les formats acceptés.

[Guide de connexion](https://www.psychologue.fr/agents-ia/) · [Exemples de demandes](EXEMPLES.md)

## Quatre lectures publiques

### `chercher_psy`

Choisissez le mode de consultation. Pour un cabinet, la ville est nécessaire. Le serveur présente les propositions en visio en premier et les cabinets séparément. La recherche ne contacte aucun professionnel.

| Paramètres | Utilisation |
|---|---|
| `mode` | `message`, `visio` ou `cabinet`. |
| `ville`, `rayon_km` | Recherche en cabinet. Rayon de 1 à 70 km, 70 par défaut. |
| `theme`, `langue` | Quelques mots suffisent. Évitez les récits personnels. |
| `prix_max_seance_euros` | Prix maximal en euros d’une séance en visio. |
| `creneau_sous_jours` | Premier créneau sous 1 à 14 jours. |
| `delai_reponse_max_heures` | Délai de réponse constaté. À distinguer de la date de la séance. |
| `nombre_max` | De 1 à 10, cinq par défaut. En cabinet, même si vous demandez dix résultats, vous obtenez au plus cinq profils de l’équipe en visio puis cinq cabinets. Une limite plus basse vaut pour chaque groupe. Avec les options de visio ci-dessous, trois profils au plus par page. |

Pour la visio, les options suivantes activent la recherche stricte par défaut. N’indiquez ni ville ni rayon.

| Options de visio | Utilisation |
|---|---|
| `strict` | Utilisez `true` pour un critère impératif. Sans correspondance, demandez l’accord avant d’élargir. Avec `false`, les alternatives peuvent assouplir le thème, la langue, le délai de réponse ou le prix. Les horaires restent impératifs. |
| `date_debut`, `date_fin` | Dates locales incluses au format AAAA-MM-JJ. Un début seul vise une seule journée. |
| `heure_debut`, `heure_fin` | Heures de début de séance incluses, de 00:00 à 23:59. Pour traverser minuit, séparez les deux jours. |
| `fuseau_horaire` | Fuseau IANA, par défaut `Europe/Paris`. |
| `page` | Commencez à 1. Utilisez la page suivante indiquée avec les mêmes critères. Recommencez à 1 si la recherche change. |
| `psy_id`, `instant_choisi` | Actualisez un seul profil, sans page. Pour revérifier un créneau, reprenez aussi son instant UTC exact. |

Dans les cartes d’une recherche en cabinet, « Par messages » reprend les profils de la sélection en visio qui proposent aussi le suivi écrit. Ces personnes ne s’ajoutent pas au total.

En recherche classique, des alternatives peuvent être proposées automatiquement. Présentez les écarts et les remarques avant les liens. Comparez uniquement les informations disponibles sur chaque fiche, notamment la note et le nombre d’avis par mode. Aucun filtre de note minimale n’est proposé.

Avec les horaires détaillés, présentez la date, l’heure, le fuseau, le tarif et la durée de chaque séance. Conservez son lien de présélection. Une disponibilité peut changer avant la confirmation sur le site. Le connecteur ne permet pas de réserver, déplacer, annuler ou payer une séance.

### `comment_ca_marche`

Sans paramètre, consultez tous les sujets. Pour cibler la réponse, passez une liste dans `sujets` parmi `modes`, `prix`, `remboursement`, `securite`, `qualite`, `annulation` et `urgence`. L’aide précise aussi l’accès aux outils.

### `tests_disponibles`

Sans paramètre, consultez le catalogue publié. Distinguez les tests des bilans à transmettre. Un bilan ne produit pas de score clinique.

### `questionnaire_test`

Utilisez le `slug` du test choisi pour lire les questions et les choix. Cette consultation ne commence aucune tentative. Ne collectez pas de réponses lors d’une simple découverte.

## Deux outils de premier contact

### `creer_compte`

Si la liaison est disponible, proposez-la en priorité. Sinon, une personne adulte peut demander son inscription par l’assistant. Elle indique son `email`, confirme sa majorité et sa demande, puis accepte les conditions générales et la politique de confidentialité. L’assistant ne répond pas à sa place.

Les champs `personne_majeure`, `demande_par_la_personne`, `conditions_acceptees` et `agent` sont obligatoires. Indiquez le nom de l’assistant selon le schéma, ou `autre`.

**Compte seul** — Omettez `psy_id` et `mode`. Aucun psychologue n’est affecté et aucun message n’est envoyé.

**Avec un choix volontaire** — Renseignez ensemble `psy_id` et `mode` (`message` ou `visio`) après accord sur le traitement des données par ce professionnel. Seul ce parcours peut fournir une `reference_contact`, valable 24 heures. Le choix du psychologue ne vaut pas accord d’envoi. En cas d’échec signalé du courriel d’inscription, attendez une nouvelle demande explicite de la personne. Ne relancez jamais l’inscription automatiquement.

### `ecrire_au_psy`

Préparez le `resume` avec la personne, à la première personne, en 35 mots au moins. Vérifiez le destinataire, faites relire le texte et attendez la confirmation explicite, y compris pour le traitement des données par le psychologue choisi.

Confirmez `personne_majeure`, `demande_par_la_personne` et `conditions_acceptees` avec la personne. Précisez l’assistant dans `agent`. Utilisez un seul des deux parcours.

- **Compte relié.** Utilisez le `psy_id` du professionnel choisi. Si une liaison est nécessaire, la personne la valide sur le site. Le psychologue peut lire le premier message enregistré après le choix de la formule.
- **Inscription avec choix du psychologue.** Utilisez la `reference_contact` seule. Sans téléphone vérifié par SMS, le résumé n’est ni conservé ni envoyé. Une vérification ultérieure ne déclenche aucun envoi. Avec cette référence, ne confirmez jamais l’enregistrement ni la remise.

Ne recommencez pas automatiquement. Vérifiez la messagerie avec la personne et redemandez son accord avant tout nouvel envoi. Pour poursuivre une conversation, utilisez l’outil de réponse.

## Profil et messages après liaison

La personne autorise elle-même la liaison sur Psychologue.fr avec vérification par e-mail puis SMS. Ne demandez jamais ses codes. L’accès dépend des droits de son espace patient.

| Outil | Demande et résultat |
|---|---|
| `mon_compte` | Lire son profil, sans paramètre ni modification. |
| `mes_conversations` | Lister les conversations visibles, sans paramètre. Vérifier le droit de réponse avant de proposer un envoi. |
| `messages_non_lus` | Consulter le compteur à la demande, sans paramètre ni création d’alerte. |
| `lire_mes_messages` | Lire les messages accessibles du fil `conversation_id` sans les marquer comme lus. |
| `repondre_au_psy` | Après relecture et accord, envoyer `texte` dans le fil `conversation_id`. La citation `reponse_a` est facultative. En cas de reprise du même envoi, conserver la même `cle_envoi`. |

## Tests et bilans après accord supplémentaire

Ces outils nécessitent un compte relié, un téléphone vérifié par SMS et un accord spécifique pour les tests et bilans. Respectez les questions, les choix et les avertissements du site. Ne déduisez aucune réponse et ne calculez ni n’interprétez les résultats.

| Outil | Demande et résultat |
|---|---|
| `mes_tests` | Consulter jusqu’à 50 tests terminés, sans paramètre. |
| `commencer_mon_test` | Fournir le `slug` choisi et une `cle_operation` obligatoire. Lire ensuite les questions avec `questionnaire_test`. Une nouvelle tentative voulue demande une nouvelle clé. |
| `repondre_mon_test` | Enregistrer le choix explicite `choice_id` pour la question `question_id` de la tentative `tentative_id`. |
| `terminer_mon_test` | Terminer la tentative `tentative_id` sans partager le résultat. Pour une roue, transmettre uniquement les valeurs déclarées dans `scores_roue`. |
| `resultat_mon_test` | Relire le résultat de la tentative `tentative_id` et ses avertissements. |
| `partager_resultat_test` | Après confirmation spécifique du résultat et du destinataire, partager la tentative terminée `tentative_id` avec `confirmer_partage`. |
| `lire_mon_bilan` | Lire les chapitres et questions du bilan choisi par son `slug`. |
| `transmettre_mon_bilan` | Faire relire les réponses et confirmer le psychologue indiqué par `lire_mon_bilan`. Fournir `slug`, `cle_operation`, `destinataire_psy_id`, `answers` et `confirmer_transmission`. Au moins une réponse, une seule par question. Chaque réponse contient `question_id` et `value`. |

### Reprendre après une interruption

Pour le démarrage d’un test et la transmission d’un bilan, chaque demande a sa propre clé. Si la réponse se perd, attendez que la personne demande explicitement de reprendre. Réutilisez la même clé et les mêmes paramètres, y compris les réponses et le destinataire du bilan. Le service retrouve alors la tentative ou la transmission existante, sans doublon. Aucun renvoi automatique. Ne changez jamais de clé pour contourner un refus.

Un **nouvel envoi volontaire** du bilan exige une nouvelle relecture, un nouvel accord sur le contenu et le destinataire, et une nouvelle clé. Gardez les clés privées.
