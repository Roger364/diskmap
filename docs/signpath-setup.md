# SignPath — configuration des variables et secrets

Pour activer la signature SignPath dans le workflow `build.yml`, configurer dans
GitHub → Settings → Secrets and variables → Actions :

Variables (repo variable) :
- `SIGNPATH_ORGANIZATION_ID` — identifiant de l'organisation SignPath.

Secrets (repo secret) :
- `SIGNPATH_API_TOKEN` — jeton API SignPath (scope submit signing request).

Optionnel (fallback PFX si SignPath indisponible) :
- `CODE_SIGNING_PFX` — certificat PFX encodé en base64.
- `CODE_SIGNING_PASSWORD` — mot de passe du PFX.

Le workflow détecte automatiquement `SIGNPATH_ORGANIZATION_ID` :
- si présent → soumission SignPath (wait-for-completion) ;
- sinon → fallback PFX ou release unsigned avec avertissement.
