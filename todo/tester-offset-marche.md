# Tester l'offset de temps de marche dans l'interface HA

Repris tel quel du `TODO.md` (18/12/2026) :

- [ ] **Tester l'offset de temps de marche.** Paramètres → Appareils et services →
  Public Transports → une entrée → *Configurer*. Mettre p. ex. `8` dans « Temps pour
  rejoindre l'arrêt (min) », Valider. Sémantique retenue = **« avant de partir »** :
  l'**état** = (minutes du prochain passage rattrapable) − offset (ex. passages 3/20/28 →
  état `12`, car le 3 est manqué et 20 − 8 = 12), ou `unknown` si aucun n'est rattrapable.
  Les **attributs** `next_times` / `next_passages` gardent les **heures d'arrivée réelles**
  de tous les passages (3, 20, 28) — l'offset ne s'applique qu'à l'état. Les scalaires de
  tête (`line`/`destination`) décrivent le passage rattrapable (celui de l'état), pas
  l'imminent. Offset `0` → état = heure d'arrivée brute (comportement d'origine).
