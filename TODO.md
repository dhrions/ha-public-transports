# TODO

Backlog technique de **public_transports for Home Assistant** — le détail *comment faire*.
La direction produit (*quoi atteindre*) vit dans `ROADMAP.md`.

## Validation en usage réel (v0.8.x, sur `vivid-yam`)

> Les tests unitaires passent, mais le comportement visible des deux features ci-dessus
> n'a pas encore été confirmé à la main dans l'interface HA. Une fois vérifié, cocher.

- [ ] **Tester l'offset de temps de marche.** Paramètres → Appareils et services →
  Public Transports → une entrée → *Configurer*. Mettre p. ex. `8` dans « Temps pour
  rejoindre l'arrêt (min) », Valider. Sémantique retenue = **« avant de partir »** :
  l'**état** = (minutes du prochain passage rattrapable) − offset (ex. passages 3/20/28 →
  état `12`, car le 3 est manqué et 20 − 8 = 12), ou `unknown` si aucun n'est rattrapable.
  Les **attributs** `next_times` / `next_passages` gardent les **heures d'arrivée réelles**
  de tous les passages (3, 20, 28) — l'offset ne s'applique qu'à l'état. Les scalaires de
  tête (`line`/`destination`) décrivent le passage rattrapable (celui de l'état), pas
  l'imminent. Offset `0` → état = heure d'arrivée brute (comportement d'origine).

- [ ] **Tester l'override d'offset par ligne/sens (étape avancée).** Même écran, activer
  « Régler l'offset par ligne/sens », Valider → une 2ᵉ page s'ouvre avec un champ par
  capteur (libellé = ligne + sens). Mettre une valeur sur un seul, laisser les autres
  vides, Valider. Attendu : seul ce capteur applique son offset propre ; les autres gardent
  le défaut de l'entrée.

- [ ] **Tester le sous-ensemble de lignes.** Ne se règle qu'à la **création** d'une entrée
  (le choix de ligne ne se refait pas via les options). *Ajouter une entrée* sur un arrêt
  multi-lignes (ex. un pôle type Gaîté), et à l'étape « Ligne(s) » décocher certaines
  lignes. Attendu : seuls les capteurs des lignes cochées sont créés (un par ligne × sens),
  aucun pour les lignes décochées. Tout coché (ou rien) = toutes les lignes.

## Conception

- [x] **Quota API + appels du jour rattachés à un arrêt arbitraire, à déplacer dans une
  entrée dédiée** (cf. ROADMAP 🟠, « Architecture des entrées »). Résolu (2026-09-04) sans
  la refonte hub+subentries envisagée initialement — l'`unique_id` de
  `PublicTransportsQuotaSensor`/`CallsTodaySensor` (`quota_{key}`/`calls_today_{key}`) s'est
  avéré déjà indépendant de l'entrée, donc aucun risque d'orpheliner leur historique en
  déplaçant leur propriété.
  - **Solution retenue** : une entrée « {compagnie} - Quota API » auto-provisionnée
    (`QUOTA_HUB_KIND` dans `const.py`), jamais créée par l'utilisateur. Déclenchée par
    `__init__._ensure_quota_hub` (fire-and-forget `hass.async_create_task`) au premier setup
    d'une entrée-arrêt sans hub existant pour sa compagnie, via le mécanisme standard HA
    `ConfigFlow.async_step_integration_discovery` + `async_set_unique_id` +
    `_abort_if_unique_id_configured` (`config_flow/flow.py`) — ce dernier couple gère aussi
    la course entre plusieurs entrées-arrêts démarrées en parallèle. Supprimée en cascade
    par `__init__.async_remove_entry` quand la dernière entrée-arrêt d'une compagnie est
    supprimée. `sensor.async_setup_entry` n'arbitre plus rien : le hub crée exactement les 2
    capteurs diagnostiques, une entrée-arrêt exactement ses `PublicTransportsSensor`.
  - **Non fait, écarté** : refonte hub+subentries des arrêts eux-mêmes (token saisi au
    niveau hub, arrêts en sous-entrées) — bien plus lourd, changerait le config flow et le
    stockage du token pour un bénéfice hors sujet ici (le problème n'était que le quota).

## Distribution (cf. ROADMAP 🔵)

> Deux voies distinctes, indépendantes l'une de l'autre : le dépôt HACS par défaut
> (magasin intégré, barre administrative) et Home Assistant Core (livré avec HA, barre
> technique — cf. blocage ci-dessous). Discuté le 2026-09-03 ; ne pas confondre les deux
> dans une seule case ROADMAP à cocher globalement.

- [ ] **Dépôt HACS par défaut** : ouvrir une PR sur `home-assistant/brands` avec
  l'icône/logo pour le domaine `public_transports` (obligatoire, indépendant de HACS —
  sert aussi si la voie Core est visée un jour), puis une PR d'ajout sur `hacs/default`
  et passer la validation automatique (action `hacs/action`). Prérequis déjà en place
  côté dépôt (`hacs.json`, releases taguées via semantic-release, README, manifest
  conforme).

- [ ] **Home Assistant Core — bloqué en l'état** : Core interdit l'I/O synchrone
  (`requests`), exige `aiohttp` via `async_get_clientsession`. Vérifié le 2026-09-03 :
  `siri-lite==0.12.0` (dépendance de ce dépôt) importe `requests` dans `discovery.py`,
  `web.py`, `http_client.py`, `lines.py`, `icar.py` — entièrement synchrone. Avant toute
  soumission Core, il faut réécrire `siri-lite` en async (ou l'envelopper), puis viser le
  Quality Scale (Bronze a minima : `DataUpdateCoordinator`, erreurs typées, pas d'appel
  bloquant, typing strict, `strings.json` complet). Ne pas soumettre à Core avant ce
  refactor — pas un point de process, un blocage technique dur.

- [ ] **hassfest volontairement non bloquant** (`.github/workflows/hassfest.yaml`,
  `continue-on-error: true` depuis le 2026-09-04). Deux constats hassfest sur ce dépôt :
  le `CONFIG_SCHEMA` manquant est **corrigé** (`__init__.py`,
  `cv.config_entry_only_config_schema`) ; reste l'erreur `CONFIG_FLOW` « Config flows need
  to be defined in the file config_flow.py », structurelle et **assumée** — le config flow
  est un sous-package `config_flow/` (modularisation voulue, cf. `♻️ refactor` du
  2026-09-03), que le linter statique de hassfest ne reconnaît pas alors que HA le charge
  sans problème à l'exécution. hassfest n'est **pas** le gardien de la voie HACS par défaut
  (c'est `hacs/action` + brands), donc cet échec ne bloque pas la distribution visée.
  **Condition de réactivation** (retirer `continue-on-error`) : uniquement le jour où la
  voie Core est réellement engagée — ce qui suppose de toute façon de revenir à un
  `config_flow.py` unique ET de lever le blocage async ci-dessus.
