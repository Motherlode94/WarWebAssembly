# Règles du dépôt — WarWebAssembly

## Ce dépôt

L'infrastructure WebAssembly partagée de WarLike : un chargeur minimal et un module d'essai (WWA01), une mémoire linéaire bornée et son ABI (WWA02), et un petit site de présentation. Module ESM sans dépendance, Node 22.

## Avant de proposer un changement

```sh
npm test
```

## Interdit ici

- Annoncer une chaîne de compilation native, un allocateur, une isolation ou des liaisons applicatives qui n'existent pas encore : le README dit ce qui est livré, lot par lot (WL-HONEST-001).
- Charger un module non fiable, ou élargir en silence les imports donnés à un module : chaque import accorde une capacité.
- Retirer les bornes de la mémoire (taille, croissance, accès hors limites) ou changer l'ABI (little-endian, i32/f32, octets, UTF-8) sans version nouvelle et sans test (WL-COMPAT-001).
- Ajouter une dépendance d'exécution, ou un binaire `.wasm` dont la source n'est pas dans le dépôt.
- Affaiblir `_headers` : `'wasm-unsafe-eval'` est la seule exception, `'unsafe-eval'` et `'unsafe-inline'` restent exclus (WL-WEB-004).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
