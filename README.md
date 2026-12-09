# THE HIVE LOGISTICS

Site vitrine de THE HIVE LOGISTICS : convoyage automobile, coordination de flotte et logistique automobile sur mesure.
Production : <https://thehivelogistics.fr>.

> Reprise du projet : commencer par **[HANDOVER.md](HANDOVER.md)** (infrastructure, accès, déploiement, dette connue).

## Architecture

Monorepo modulaire :

| Dossier | Contenu | Hébergement PROD |
|---|---|---|
| `apps/web` | Next.js 16 (App Router), TypeScript strict, Tailwind 4, GSAP/Lenis | Vercel |
| `apps/api` | FastAPI (Python 3.13), SQLAlchemy async, Alembic, worker de notifications e-mail | Railway (API + worker + PostgreSQL) |
| `contracts/openapi` | Contrat OpenAPI de l'API publique (source de vérité, vérifié contre le code) | — |
| `infra/compose` | PostgreSQL de développement (Docker Compose) | — |
| `docs` | PRD, architecture, ADR, modèle de données, menace, UX | — |

Flux principal : les formulaires Contact et Devis du site appellent des Server Actions Next.js, qui envoient la demande à l'API (`POST /api/v1/contact-messages`, `POST /api/v1/quote-requests`). L'API valide Cloudflare Turnstile, enregistre le lead en base de façon idempotente et met une notification en file. Le worker envoie ensuite l'e-mail interne via SMTP (Resend).

## Démarrage rapide (DEV)

Prérequis : Node.js 24.18.1, pnpm 10.16.1, Python 3.13, [uv](https://docs.astral.sh/uv/), Docker.

```sh
pnpm install
cp infra/compose/.env.template infra/compose/.env
cp apps/api/.env.template apps/api/.env
cp apps/web/.env.template apps/web/.env.local
docker compose -f infra/compose/docker-compose.dev.yml up -d
pnpm api:migrate:upgrade
pnpm api:dev      # API sur http://127.0.0.1:8000
pnpm web:dev      # Site sur http://localhost:3000
```

Procédure détaillée (PowerShell, worker, tests d'intégration) : [docs/development/LOCAL-SETUP.md](docs/development/LOCAL-SETUP.md).

## Vérifications

| Commande | Rôle |
|---|---|
| `pnpm check` | Lint, typage et build du site, lint/typage/dérive OpenAPI et tests unitaires de l'API |
| `pnpm web:test` | Tests unitaires du site (Vitest) |
| `pnpm api:test:integration` | Tests API sur PostgreSQL réel (Docker requis) |
| `pnpm api:test:migrations` | Tests des migrations Alembic |

La CI GitHub Actions (`.github/workflows/ci.yml`) rejoue ces contrôles sur chaque PR vers `main`.

## Documentation

- [HANDOVER.md](HANDOVER.md) : passation et exploitation
- [TECH_DEBT.md](TECH_DEBT.md) : dette technique connue et pistes
- [docs/product/THL-PRD.md](docs/product/THL-PRD.md) : cahier des charges V1
- [docs/architecture/](docs/architecture/) : architecture, environnements, modèle de données, menace, stratégie de test, ADR
- [docs/ux/](docs/ux/) : direction artistique et expérience
