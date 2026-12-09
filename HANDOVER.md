# Passation — THE HIVE LOGISTICS V1

Document de passation de la V1, livrée par Kyria Zaire à Jores et à son équipe technique.
État au 09/12/2026, branche `main`.

- **Partie 1** : pour Jores (sans prérequis technique).
- **Partie 2** : pour le développeur qui reprend le projet.

---

## Partie 1 — Pour Jores

### Ce qui est livré

Le site <https://thehivelogistics.fr> comprend les pages Accueil, Services, À propos, Contact/Devis, Mentions légales et Politique de confidentialité. Les formulaires Contact et Devis enregistrent chaque demande en base de données et envoient une notification par e-mail à `contact@thehivelogistics.fr`.

Hors V1, conformément au cahier des charges : comptes clients, réservation et paiement en ligne, back-office, CMS, multilingue.

### Contenu de l'archive

| Élément | Rôle |
|---|---|
| `source/` | Code source complet de la V1 et sa documentation, lisible directement |
| `the-hive-logistics.bundle` | Le même code avec **tout l'historique des modifications** (Git), à transmettre au développeur |
| `LISEZ-MOI.txt` | Mode d'emploi de l'archive |

L'archive ne contient **aucun mot de passe ni aucune clé secrète**. Ils restent dans les services d'hébergement et se transmettent par la reprise des comptes ci-dessous.

### Services en ligne et accès à transférer

Le site repose sur six services. Ils doivent passer au nom de THE HIVE LOGISTICS, ou être partagés avec votre développeur, pour qu'il puisse intervenir sans Kyria.

| Service | Rôle | Titulaire actuel | Action |
|---|---|---|---|
| **IONOS** | Nom de domaine `thehivelogistics.fr` et DNS | Jores | Aucune. Donner un accès au développeur si besoin. |
| **Vercel** | Hébergement du site | Kyria | Transférer le projet `the-hive-logistics` vers une équipe Vercel de Jores |
| **Railway** (offre Pro, payante) | Hébergement de l'API, du worker d'e-mails et de la base de données | Kyria (espace personnel) | Transférer le projet `prolific-integrity` vers un espace Railway de Jores |
| **Resend** | Envoi des e-mails de notification | Kyria | Transférer le compte ou recréer une clé SMTP sur un compte de Jores |
| **Cloudflare** (Turnstile) | Protection anti-robots des formulaires | Kyria | Transférer, ou recréer le widget sur un compte de Jores et mettre à jour les clés |
| **GitHub** | Dépôt du code source | Kyria (`Kyria-Zaire/The-Hive-Logistics`) | Transférer le dépôt ou repartir du bundle fourni |

Recréer un service (au lieu de le transférer) oblige à générer de nouvelles clés et à les reporter dans Vercel et Railway. Votre développeur trouvera la liste des variables concernées en partie 2.

### Points qui demandent une décision de votre part

Ils sont détaillés dans [TECH_DEBT.md](TECH_DEBT.md). Les plus importants :

1. **Durée de conservation des données** : la politique de confidentialité annonce 3 ans, mais aucune suppression automatique n'est en place (dette n°1).
2. **Sauvegardes de la base** : non configurées sur Railway (dette n°4). À activer en priorité.
3. **Texte de la page À propos** : il reprend celui de l'accueil, faute de texte dédié (dette n°16).

---

## Partie 2 — Pour le développeur

### Point d'entrée

```sh
git clone the-hive-logistics.bundle the-hive-logistics
cd the-hive-logistics
git remote remove origin   # le bundle est déclaré comme origin par le clone
```

Puis suivre [README.md](README.md) et [docs/development/LOCAL-SETUP.md](docs/development/LOCAL-SETUP.md).

Prenez le **bundle**, pas le dossier `source/`, comme base de travail. `source/` est un instantané de lecture : l'outillage des agents IA du projet en a été retiré (`.claude/`, `.cursor/`, `AGENTS.md`, `CLAUDE.md`, etc.), alors que le job `governance` de la CI en dépend. Le bundle contient le dépôt complet. Si vous retirez cet outillage, supprimez aussi le job `governance` de `.github/workflows/ci.yml`.

Lectures dans l'ordre : `docs/product/THL-PRD.md`, `docs/architecture/ARCHITECTURE-SPINE.md`, les ADR de `docs/architecture/adr/`, puis `TECH_DEBT.md`.

### Infrastructure PROD

```text
Visiteur ──► thehivelogistics.fr (Vercel, Next.js)
                 │ Server Actions (serveur à serveur, pas de CORS)
                 ▼
             api.thehivelogistics.fr (Railway, service « api », FastAPI)
                 │                              ▲
                 ▼                              │ Turnstile siteverify
             PostgreSQL (Railway, réseau privé) ◄── service « worker » ──► smtp.resend.com:587
```

| Composant | Détail |
|---|---|
| Site | Projet Vercel `the-hive-logistics`, lié depuis la racine du dépôt (`vercel link`). Auto-déploiement Git **désactivé** (`apps/web/vercel.json`). |
| API + worker | Une seule image Docker (`apps/api/Dockerfile`) pour deux services Railway : `api` (Uvicorn, healthcheck `GET /api/v1/health/ready`) et `worker` (`python -m thl_api.notifications.worker`). |
| Migrations | `alembic upgrade head` en commande de pré-déploiement du service `api`. |
| DNS | IONOS : `api.thehivelogistics.fr` en CNAME vers la cible Railway. |
| E-mail | Resend en SMTP, de `noreply@thehivelogistics.fr` vers `contact@thehivelogistics.fr`. |

Décisions et dérogations : [ADR-008](docs/architecture/adr/ADR-008-backend-hosting-railway.md).

### Déploiement

La promotion en PROD est **manuelle et volontaire** (voir `docs/architecture/ENVIRONMENTS.md`). Aucune CI ne déploie.

1. Faire passer `pnpm check` en local et obtenir une CI verte sur la PR.
2. Merger dans `main`.
3. Site : `vercel deploy --prod` depuis la racine du dépôt (projet lié via `vercel link`).
4. API et worker : `railway up` sur chaque service concerné (projet lié via `railway link`).
5. Contrôler `https://api.thehivelogistics.fr/api/v1/health/ready` (200), puis envoyer un formulaire de test et le purger ensuite (voir « Opérations courantes »).

### Variables d'environnement PROD

Les noms seuls figurent ici. Les valeurs sont dans Vercel et Railway, jamais dans le dépôt.

**Vercel (site)**

| Variable | Rôle |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | URL canonique (`https://thehivelogistics.fr`) |
| `NEXT_PUBLIC_API_URL` | Origine de l'API, sans `/api/v1` (`https://api.thehivelogistics.fr`). Lue côté serveur par les Server Actions. |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Clé de site du widget Turnstile PROD |

**Railway — service `api`** (validées au démarrage par `apps/api/src/thl_api/config.py` ; l'API refuse de démarrer s'il en manque une)

| Variable | Rôle |
|---|---|
| `THL_ENV` | `prod` |
| `DATABASE_URL` | Schéma **`postgresql+psycopg://`** obligatoire (la variable native Railway en `postgresql://` ne convient pas) |
| `PRIVACY_POLICY_VERSION` | Version de la politique de confidentialité enregistrée avec chaque lead |
| `IDEMPOTENCY_HMAC_SECRET_CURRENT` / `_VERSION` | Secret HMAC d'idempotence |
| `FINGERPRINT_HMAC_SECRET_CURRENT` / `_VERSION` | Secret HMAC d'empreinte |
| `RATE_LIMIT_HMAC_SECRET_CURRENT` / `_VERSION` | Secret HMAC du rate limit |
| `RATE_LIMIT_QUOTE_REQUESTS_MAX` / `_WINDOW_SECONDS` | Seuil des demandes de devis |
| `RATE_LIMIT_CONTACT_MESSAGES_MAX` / `_WINDOW_SECONDS` | Seuil des messages de contact |
| `TURNSTILE_SECRET_KEY` | Clé secrète du widget Turnstile PROD |
| `TURNSTILE_EXPECTED_HOSTNAME` | `thehivelogistics.fr` |
| Optionnelles | `LOG_LEVEL`, `IDEMPOTENCY_TTL_SECONDS`, `FINGERPRINT_ALGO_VERSION`, `TRUSTED_PROXY_CIDRS`, `*_HMAC_SECRET_PREVIOUS` / `_VERSION` (rotation) |

**Railway — service `worker`** (moindre privilège : ni secret Turnstile ni secret HMAC)

| Variable | Rôle |
|---|---|
| `DATABASE_URL` | Même base, même schéma `postgresql+psycopg://` |
| `NOTIFICATION_SMTP_HOST` / `_PORT` / `_USER` / `_PASSWORD` | Resend SMTP |
| `NOTIFICATION_SMTP_STARTTLS` / `_USE_TLS` | `true` / `false` sur le port 587 |
| `NOTIFICATION_EMAIL_FROM` / `NOTIFICATION_EMAIL_TO` | Expéditeur et destinataire des notifications |
| Optionnelles | `WORKER_ID`, `WORKER_POLL_INTERVAL_SECONDS` |

### Opérations courantes

- **Rotation d'un secret HMAC (idempotence, empreinte)** : passer la valeur courante dans `*_PREVIOUS` avec sa version, définir une nouvelle valeur `*_CURRENT` avec une version incrémentée, redéployer. L'ancienne clé reste utilisée en lecture pour retrouver les enregistrements existants. Ne retirer `*_PREVIOUS` qu'une fois ces enregistrements expirés (`IDEMPOTENCY_TTL_SECONDS` pour l'idempotence). Le secret du rate limit n'a pas de variante `PREVIOUS` : le changer remet simplement les compteurs à zéro.
- **Changement de clés Turnstile** : mettre à jour `NEXT_PUBLIC_TURNSTILE_SITE_KEY` (Vercel) **et** `TURNSTILE_SECRET_KEY` (Railway `api`), puis redéployer les deux.
- **Purge d'un lead de test en PROD** : panneau Data de Railway. Le `DELETE` doit **toujours** être borné par un `WHERE` sur la référence du lead, et les tables enfants être purgées d'abord (`ON DELETE RESTRICT`). Voir dette n°6.
- **Remplacement d'une image du site** : renommer le fichier plutôt que l'écraser, sinon le cache d'images Next/Vercel sert l'ancienne version (dette n°19).
- **Données** : aucune donnée de PROD ne doit être copiée en DEV. Le DEV fonctionne sur une base Docker locale jetable.

### Dette technique prioritaire

Liste complète : [TECH_DEBT.md](TECH_DEBT.md). À traiter en premier :

| # | Sujet | Pourquoi |
|---|---|---|
| 4 | Sauvegardes PostgreSQL non configurées | Risque de perte de données |
| 1 | Purge à 3 ans non implémentée | Engagement RGPD public |
| 3 | Fin de secret possible dans les logs en cas d'erreur de configuration | Sécurité : `hide_input_in_errors=True` |
| 2 | Rate limit partagé entre tous les visiteurs | Sécurité : Turnstile reste la seule vraie barrière |
| 28 | Pas de Content-Security-Policy en PROD | Sécurité |

### Conventions à conserver

- TypeScript strict côté site, mypy strict et Ruff côté API.
- Le contrat `contracts/openapi/openapi.yaml` fait foi : `pnpm api:openapi:check` détecte toute dérive avec le code.
- Toute évolution du schéma passe par une migration Alembic versionnée.
- Aucun secret dans le dépôt. Seuls les fichiers `.env.template` sont versionnés.
