# Migration vers Forgejo (git.shahilapp.tech) — état et audit

## Statut

- Dépôt privé créé : https://git.shahilapp.tech/ShahilAppDev/loubna (branche par défaut `main`).
- Copie complète vérifiée : 10 branches avec SHA identiques à GitHub, historique complet (232 commits sur `main`), aucun tag, pas de Git LFS.
  Un clone Forgejo passe `npm ci`, `tsc --noEmit` et `npm run build`.
- Remotes : `origin` = GitHub (inchangé), `forgejo` = Forgejo. Aucune bascule faite.
- CI/CD Forgejo : workflow prêt dans `.forgejo/workflows/deploy.yml`, déclenchement **manuel** (`workflow_dispatch`) tant que
  le runner et les secrets ne sont pas en place et que la bascule n'est pas validée.

### Activer le déploiement Forgejo
1. Installer et enregistrer un runner `act_runner` (label `ubuntu-latest`) pouvant joindre le VPS en SSH.
2. Créer les secrets du dépôt Forgejo (liste ci-dessous).
3. Lancer le workflow à la main (Actions → Deploy to Hetzner VPS (Forgejo) → Run) et vérifier le site.
4. Seulement ensuite : décommenter `push: branches: [main]` dans le workflow Forgejo et désactiver `.github/workflows/deploy.yml`
   (sinon deux déploiements concurrents sur le même VPS).

## Audit du dépôt (réalisé)

| Élément | Constat |
|---|---|
| Remote | `origin` = https://github.com/Shahil-AppDev/Loubna |
| Branche par défaut | `main` (déploiement) ; branche de travail `ccr-7a66792a-3lw8t9` |
| Branches / tags | 2 branches distantes, aucun tag |
| Submodules / LFS | aucun (`.gitmodules` et `.gitattributes` absents) |
| Taille | ~3 Mo (`.git`), ~212 fichiers suivis |
| `.gitignore` | `.env*`, `*.pem`, `private-products/`, `*.pdf` ignorés |

### Points de sécurité AVANT toute copie de l'historique

1. **`DUERP en ligne.pdf` (produit payant) est présent dans l'historique** : ajouté par `3d1d4bc`, retiré par `ab8bb2e`.
   Un `git push --mirror` / `--all` le copierait dans Forgejo. Décision à prendre : copier tel quel (dépôt privé)
   ou réécrire l'historique (`git filter-repo --path "DUERP en ligne.pdf" --invert-paths`) — non fait sans accord explicite.
   Si le PDF a déjà été exposé sur GitHub, le considérer comme compromis (régénérer / changer son lien de livraison).
2. `Site Loubna.pdf` est encore suivi par Git malgré `*.pdf` dans `.gitignore` : à retirer (`git rm --cached`) si privé.
3. `.env.example` / `.env.local.example` : exemples seulement (aucun secret détecté), à confirmer à la relecture.
4. `GITHUB-SECRETS.md` / `GITHUB_SECRETS.md` : documentation de noms de secrets, à relire avant copie.

## CI/CD — dépendances GitHub

| Workflow | Déclencheur | Compatible Forgejo Actions ? |
|---|---|---|
| `.github/workflows/deploy.yml` | push `main` + manuel | Quasi : `actions/checkout`, `setup-node` OK ; copier vers `.forgejo/workflows/` |
| `.github/workflows/deploy-production.yml` | manuel | `upload/download-artifact@v4` : problématique sur Forgejo (utiliser v3 ou une alternative) |

À adapter :
- dossier `.forgejo/workflows/` (Forgejo lit aussi `.github/workflows/`) ;
- un **runner Forgejo** (`act_runner`) avec Node 20 et accès SSH au VPS Hetzner ;
- recréer les secrets du dépôt : `HETZNER_DEPLOY_SSH_KEY`, `HETZNER_KNOWN_HOSTS`, `HETZNER_DEPLOY_HOST/PORT/USER`,
  `DEPLOY_PATH`, `APP_PORT`, `PM2_APP_NAME`, `HEALTHCHECK_URL`, `RESEND_API_KEY`, `CONTACT_EMAIL_TO/FROM`,
  `SUMUP_API_KEY`, `SUMUP_MERCHANT_CODE`, `SUMUP_WEBHOOK_SECRET`, `NEXT_PUBLIC_SUMUP_PUBLIC_KEY`,
  `POSTGRES_*`, `SESSION_SECRET`, `DUERP_PDF_PRIVATE_PATH`, `DIGITAL_DUERP_SALES_ENABLED`, `DOCUMENT_STORE_ENABLED` ;
- URLs `github.com` codées en dur : `deploy-to-vps.sh`, `SETUP-SSH-KEY.md`, `GITHUB-SECRETS.md`, `README-DEPLOYMENT.md` ;
- ne pas basculer le déploiement tant que le workflow Forgejo n'a pas été testé en parallèle.
