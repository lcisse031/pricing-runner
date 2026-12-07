# pricing-runner

Exécute les calculs de [pricing_lib](https://github.com/lcisse031/pricing-lib) (dépôt privé) sur GitHub Actions.
Aucun code de pricing ici : chaque workflow récupère pricing_lib avec une clé de déploiement en lecture seule.

| Workflow | Déclenchement | Rôle |
|---|---|---|
| `compute.yml` | API Render (workflow_dispatch, `job_id`) | Pricing Monte Carlo, backtest, risques ; résultat écrit dans Supabase |
| `nightly.yml` | cron-job.org lun–ven 19h45 (Paris), ou manuel | Cours, taux, dividendes, surfaces SSVI, Heston → Supabase |

## Secrets du dépôt (Settings → Secrets and variables → Actions)

| Nom | Contenu |
|---|---|
| `PRICING_LIB_DEPLOY_KEY` | Clé SSH privée dont la clé publique est une deploy key (lecture seule) de pricing-lib |
| `SUPABASE_URL` | URL du projet Supabase |
| `SUPABASE_SERVICE_KEY` | Clé service role Supabase |

Les journaux des workflows d'un dépôt public sont publics : ils n'affichent que des identifiants de jobs,
des titres et des temps de calcul. Les secrets sont masqués par GitHub.
