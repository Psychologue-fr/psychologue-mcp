# Registre MCP officiel : préparation et publication

État vérifié le 10 décembre 2026. **Dossier préparé ; serveur non inscrit.** La préparation ne publie ni preuve DNS, ni fichier de preuve HTTP, ni entrée de registre. Les étapes signalées « après autorisation » sont réservées à la livraison. Le registre est encore en preview : relire ses règles avant cette opération.

## Fichier et identité

Le [server.json](../server.json) de ce dépôt public est le fichier canonique à publier. Le site expose les mêmes champs à [ce chemin](https://www.psychologue.fr/agents-ia/server.json), depuis `descriptionRegistre` dans `src/lib/agents-ia.js` du dépôt `psy-annuaire`. Toute modification de ces champs doit être reportée dans les deux dépôts et comparée avant publication. La carte `/.well-known/mcp.json` partage le nom, la description, la version, le site et le point d'accès ; le catalogue renvoie à cette carte.

| Champ | Valeur préparée |
|---|---|
| Schéma | `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` |
| Nom | `fr.psychologue/mcp` : espace de noms DNS inversé de `psychologue.fr` |
| Titre | `Psychologue.fr` |
| Version | `0.1.0`, identique à `initialize.result.serverInfo.version` constaté ; première publication encore à faire |
| Site | `https://www.psychologue.fr/agents-ia/` |
| Dépôt | `https://github.com/Psychologue-fr/psychologue-mcp`, documentation publique ; code serveur privé |
| Connexion distante | `streamable-http`, `https://mcp.psychologue.fr/mcp` ; `/mcp` est nécessaire |
| Paquet | Aucun : ni npm, ni image à publier pour ce service distant |

La description reste sous 100 caractères. Le registre prouve le contrôle du nom de domaine dans `name`, pas la propriété de l'URL distante ni une approbation par Claude, ChatGPT ou un annuaire. Les 19 outils annoncés sans liaison le 18 décembre 2026 sont décrits dans [OUTILS.md](OUTILS.md). Les autorisations effectives dépendent du compte et de l’assistant. Le contrôle des 18 outils après liaison repose sur une simulation.

## Validation sans publication

Utiliser le CLI officiel [`mcp-publisher`](https://github.com/modelcontextprotocol/registry/releases). La préparation a utilisé **v1.8.23**, sans login ni publication. Sur Mac, l'archive `darwin_arm64` ou `darwin_amd64` doit correspondre à `uname -m`. Comparer son SHA-256 avec le fichier `registry_1.8.23_checksums.txt` de la même release avant d'exécuter le binaire. Les binaires et clés ne vont pas dans ce dépôt.

Depuis la racine du dépôt, avec ce binaire dans le PATH :

```sh
mcp-publisher validate ./server.json
```

Cette commande vérifie le JSON, le schéma et les règles sémantiques ; elle ne publie rien. Pour contrôler le serveur, seuls `initialize` et `tools/list` sont nécessaires :

```sh
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"verification-registre","version":"1.0.0"}}}' \
  https://mcp.psychologue.fr/mcp
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  https://mcp.psychologue.fr/mcp
```

Attendus : version `0.1.0` et les 19 outils sans liaison de [l’inventaire](OUTILS.md). Un écart oblige à revoir la documentation avant inscription. Ne pas appeler les outils d'écriture pour vérifier le registre.

## Préparer la preuve du domaine sans la publier

**Chemin retenu : DNS TXT à `psychologue.fr`, à la racine du domaine**, jamais `_mcp-auth` ou `_mcp-registry`. L'authentification GitHub ne donne pas accès à `fr.psychologue/*`.

L'alternative HTTP demande un `200` direct à `https://psychologue.fr/.well-known/mcp-registry-auth`, sans redirection, en moins de 5 secondes et avec un corps de 4 096 octets au plus. À la vérification, cette adresse renvoie `301` vers `www`, puis `404`. Publier le fichier uniquement sur `www` ne prouverait pas le domaine racine. Aucune route supplémentaire ni modification de redirection n'est nécessaire pour le chemin DNS choisi.

Le bloc suivant crée une paire Ed25519 **locale**, hors du dépôt, et les deux fichiers nécessaires. Node 24 évite la dépendance à OpenSSL 3 sur Mac. Chaque exécution crée un nouveau dossier ; pour une mise à jour, réutiliser la clé existante plutôt que relancer ce bloc. Ne pas activer la trace shell et ne jamais afficher `private-key.hex`.

```sh
CLE_REGISTRE="$(node <<'NODE'
const { generateKeyPairSync } = require('node:crypto');
const { mkdirSync, mkdtempSync, writeFileSync } = require('node:fs');
const { homedir } = require('node:os');
const { join } = require('node:path');
const parent = join(homedir(), '.config', 'mcp-registry');
mkdirSync(parent, { recursive: true, mode: 0o700 });
const dossier = mkdtempSync(join(parent, 'psychologue-'));
const { privateKey, publicKey } = generateKeyPairSync('ed25519');
const privee = privateKey.export({ format: 'jwk' });
const publique = publicKey.export({ format: 'jwk' });
const seed = Buffer.from(privee.d, 'base64url');
if (seed.length !== 32) throw new Error('Graine Ed25519 invalide');
writeFileSync(join(dossier, 'private-key.hex'), seed.toString('hex') + '\n', { mode: 0o600, flag: 'wx' });
const preuve = 'v=MCPv1; k=ed25519; p=' + Buffer.from(publique.x, 'base64url').toString('base64') + '\n';
writeFileSync(join(dossier, 'mcp-registry-auth.txt'), preuve, { mode: 0o600, flag: 'wx' });
console.log(dossier);
NODE
)"
test -n "$CLE_REGISTRE"
cat "$CLE_REGISTRE/mcp-registry-auth.txt"
```

Seul le dernier fichier contient la **preuve publique** à copier ultérieurement. Conserver la clé privée dans le stockage sécurisé habituel des accès, avec son chemin et son propriétaire, sans la joindre à GitHub. La clé privée est une graine de 64 caractères hexadécimaux, le format attendu par `--private-key-file`, et non un fichier PEM. Aucun contenu de preuve ou clé de production n'est fourni par ce guide. Un essai local avec une clé jetable ne prouve pas le contrôle du domaine.

## Après autorisation : preuve, authentification, publication

Avant toute opération externe, la coordination vérifie l'accord couvrant **le DNS et l'inscription au registre**, les branches relues, leurs contrôles et les deux descriptions livrées. Ces commandes sont une procédure, pas des actions exécutées pendant la préparation.

1. Ajouter **un TXT** au nom `psychologue.fr.` (souvent `@` chez le fournisseur), avec comme valeur exacte le contenu de `mcp-registry-auth.txt`. Préserver tous les TXT des autres services. Noter le TTL et le responsable ; ne modifier ni A, ni AAAA, ni CNAME, ni routage Clever.
2. Vérifier la propagation et comparer au fichier public local :

   ```sh
   dig +short TXT psychologue.fr
   dig +short TXT psychologue.fr @1.1.1.1
   dig +short TXT psychologue.fr @8.8.8.8
   ```

3. Dans une nouvelle session shell, remettre `CLE_REGISTRE` au chemin sécurisé conservé, sans régénérer de clé. Le CLI doit être v1.8.23 ou une version ultérieure dont la commande a été revalidée :

   ```sh
   (
   set -eu
   test -s "$CLE_REGISTRE/private-key.hex"
   mcp-publisher login dns --domain=psychologue.fr --algorithm=ed25519 \
     --private-key-file="$CLE_REGISTRE/private-key.hex" \
     --registry=https://registry.modelcontextprotocol.io
   mcp-publisher validate ./server.json
   mcp-publisher publish ./server.json
   )
   ```

   Le sous-shell s'arrête dès le premier échec : aucun ancien jeton ne peut être utilisé pour publier après un login raté. Le login doit réussir pour le domaine exact avant de continuer. `publish` utilise le registre du jeton enregistré par `login` ; il ne prend pas de drapeau `--registry`. Le jeton local est confidentiel ; ne pas le joindre aux preuves.

4. Consigner la sortie de publication sans secret, le SHA du `server.json`, la version et l'heure ; contrôler l'entrée comme ci-dessous. En cas d'erreur, ne pas annoncer l'inscription et ne pas changer de nom pour contourner l'erreur.

La preuve DNS peut rester pour les futures connexions. Toute personne possédant la clé privée correspondante peut s'authentifier tant que sa preuve est publiée. Pour une rotation, ajouter la nouvelle preuve, valider le nouveau login, puis retirer toutes les copies de la preuve retirée en préservant les autres TXT. Un jeton déjà émis peut rester valable jusqu'à son expiration.

## Réception du registre et de l'agrégateur

Après publication autorisée, depuis la racine du dépôt :

```sh
RECEPTION_REGISTRE="$(mktemp -d)"
curl --fail-with-body --silent --show-error \
  'https://registry.modelcontextprotocol.io/v0.1/servers/fr.psychologue%2Fmcp/versions/0.1.0' \
  -o "$RECEPTION_REGISTRE/version.json"
curl --fail-with-body --silent --show-error \
  'https://registry.modelcontextprotocol.io/v0.1/servers/fr.psychologue%2Fmcp/versions/latest' \
  -o "$RECEPTION_REGISTRE/latest.json"
node - "$RECEPTION_REGISTRE/version.json" "$RECEPTION_REGISTRE/latest.json" <<'NODE'
const assert = require('node:assert/strict');
const { readFileSync } = require('node:fs');
const attendu = JSON.parse(readFileSync('server.json', 'utf8'));
for (const fichier of process.argv.slice(2)) {
  const recu = JSON.parse(readFileSync(fichier, 'utf8'));
  for (const champ of ['name', 'title', 'description', 'version', 'websiteUrl', 'repository', 'remotes']) {
    assert.deepEqual(recu.server[champ], attendu[champ], champ);
  }
  const officiel = recu._meta['io.modelcontextprotocol.registry/official'];
  assert.equal(officiel.status, 'active');
  assert.equal(officiel.isLatest, true);
  assert.ok(officiel.publishedAt);
}
console.log('Version, dernière entrée et statut actif conformes');
NODE
```

Conserver les réponses et leurs horodatages. Un `404` avant publication est attendu et n'est pas une validation. Après une future mise à jour, remplacer `0.1.0` dans la requête par la version effectivement publiée.

L'agrégateur témoin est [PulseMCP](https://www.pulsemcp.com/servers). Sa [page de soumission](https://www.pulsemcp.com/submit), vérifiée le 10 décembre 2026, annonce une **pause des nouvelles soumissions et des modifications** et une reprise automatique des entrées du registre après réouverture, sans date. L'inscription officielle ne garantit donc pas sa visibilité immédiate. Aucun formulaire n'est à soumettre pendant cette préparation.

Après l'inscription, chercher `Psychologue.fr`, `fr.psychologue/mcp` et l'URL `mcp.psychologue.fr` dans PulseMCP. Relever l'URL de fiche, la date, le nom, l'endpoint, le lien du dépôt et la version si elle est affichée. Une recherche sans résultat, une page indisponible ou la pause toujours active se consigne **non visible / non vérifié**, jamais comme un succès. La coordination conserve ce contrôle externe ouvert et fixe le prochain contrôle ; aucun délai de recopie n'est promis. Le registre explique le [fonctionnement des agrégateurs](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/registry-aggregators.mdx), sans garantie de reprise par chacun.

Le critère final de l'inscription reste : entrée officielle active conforme **et** fiche constatée dans un agrégateur. Le candidat prêt à livrer ne vaut pas réception de ces résultats externes.

## Mettre à jour une version

1. Relire les règles actuelles, `initialize`, `tools/list` et les parcours modifiés. Mettre à jour README, outils, exemples et journal. Ne pas annoncer une capacité encore masquée ou préparée seulement.
2. Préparer une nouvelle version explicite dans `server.json` et dans la découverte du site, avec la version serveur cohérente. Garder `fr.psychologue/mcp` et l'adresse stable. Le registre traite une nouvelle publication du même couple nom/version comme un conflit ; une édition administrative n'est pas le parcours normal du mainteneur.
3. Faire relire les candidats, vérifier les branches et contrôles, puis obtenir l'autorisation de livraison et d'inscription. Livrer le serveur si nécessaire, la documentation publique et les champs de découverte ; vérifier les versions réellement servies.
4. Réutiliser la clé sécurisée et la preuve DNS existantes ; refaire le login, `validate`, puis `publish` dans cet ordre. Aucune publication automatique n'est ajoutée à GitHub Actions.
5. Rejouer la réception de la version exacte, de `latest` et de l'agrégateur. Consigner séparément livraison du service, publication du registre et visibilité agrégée. Ne pas supprimer l'ancienne entrée sans décision explicite.

## Sources de la procédure

- [Authentification officielle : espace de noms, DNS et HTTP](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx).
- [Commandes officielles du publisher](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/cli/commands.md).
- [Serveurs distants](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/remote-servers.mdx), [exigences du registre](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/official-registry-requirements.md) et [API](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/api/generic-registry-api.md).

## Journal

| Date | Changement | Référence |
|---|---|---|
| 17/12/2026 | Inventaire des outils publics et sous autorisation mis à jour. Aucun enregistrement au registre par cette modification. | [Inventaire](OUTILS.md) |
| 10/12/2026 | Préparation de l'inscription, preuve DNS locale, validation, publication et mise à jour documentées ; réception externe différée à l'autorisation, pause PulseMCP explicitée. | API #636 |
