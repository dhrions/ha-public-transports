# Soumettre l'intégration à Home Assistant Core

Repris tel quel du `TODO.md` (18/12/2026) :

- [ ] **Home Assistant Core — bloqué en l'état** : Core interdit l'I/O synchrone
  (`requests`), exige `aiohttp` via `async_get_clientsession`. Vérifié le 2026-09-03 :
  `siri-lite==0.12.0` (dépendance de ce dépôt) importe `requests` dans `discovery.py`,
  `web.py`, `http_client.py`, `lines.py`, `icar.py` — entièrement synchrone. Avant toute
  soumission Core, il faut réécrire `siri-lite` en async (ou l'envelopper), puis viser le
  Quality Scale (Bronze a minima : `DataUpdateCoordinator`, erreurs typées, pas d'appel
  bloquant, typing strict, `strings.json` complet). Ne pas soumettre à Core avant ce
  refactor — pas un point de process, un blocage technique dur.
