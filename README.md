# ChamaTech — site, application et serveur de licences

| Dossier | Contenu | Adresse |
|---|---|---|
| `site/` | Site vitrine (pages, légales, vérification, suivi) | https://chamatech.stream |
| `app/` | Application ChamaTech (PWA) | https://app.chamatech.stream |
| `licence-worker/` | Code du serveur de licences (Cloudflare Worker) | https://api.chamatech.stream |
| `scripts/check.mjs` | Contrôles avant mise en ligne | — |

## Comment ça marche
Chaque fois que tu enregistres (« commit ») un changement sur la branche `main`, Cloudflare Pages republie automatiquement `site/` et `app/`. Les autres branches créent un aperçu privé, sans toucher au vrai site.

## Avant chaque mise en ligne
```
node scripts/check.mjs
```
(GitHub le lance aussi tout seul.) Il vérifie la syntaxe, la cohérence des versions, les liens, et refuse tout fichier de clés ou secret.

## Mettre à jour l'application
1. Remplace `app/index.html`.
2. Change la version à **trois endroits identiques** : `APP_VERSION` dans `app/index.html`, `version` dans `app/version.json`, `CACHE_NAME` dans `app/sw.js` (7.20 → `chamatech-v720`).
3. Commit : l'app se met à jour toute seule.

## Règles
- Dépôt **privé** (l'application contient encore sa liste de clés d'origine).
- Jamais de mot de passe, de clé de licence (`cles_licences*.csv`) ni de sauvegarde dans ce dépôt.
- Les secrets du serveur (`ADMIN_PASSWORD`, `SESSION_SECRET`, `ADMIN_PATH`) restent uniquement dans Cloudflare.
- Le serveur de licences se met à jour en collant `licence-worker/worker.js` dans l'éditeur du Worker.
