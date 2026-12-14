# Gaming Tournaments — ARENA.BAU (AWS Serverless Migration)

A neo-brutalist competitive gaming tournament platform. This project is migrating from a monolithic Node.js + Express + EJS + MongoDB Atlas setup to a **100% serverless AWS architecture** powered by **Amazon CloudFront, Amazon S3, Amazon API Gateway (HTTP API), AWS Lambda, and Amazon DynamoDB**, managed with **AWS SAM** in `ap-southeast-2`.

---

## Target AWS Architecture

| Layer | Legacy Setup | Target AWS Setup |
| :--- | :--- | :--- |
| **Static Frontend** | Express static middleware (`frontend/`) | **Amazon S3** (private bucket via OAC) + **Amazon CloudFront** |
| **Server-Side Views** | Express + EJS (`GET /view/tournament/:id`) | **AWS Lambda** via API Gateway (`backend/src/views/tournament.ejs`) |
| **API & Business Logic** | Node.js / Express on port `5000` | **API Gateway HTTP API (v2)** + **AWS Lambda** (`nodejs20.x`/`22.x`, `arm64`, `serverless-http`) |
| **Database** | MongoDB Atlas (`Gaming` DB via Mongoose) | **Amazon DynamoDB** (`@aws-sdk/lib-dynamodb`, On-Demand `PAY_PER_REQUEST`) |
| **Logs & Monitoring** | Console stdout/stderr | **Amazon CloudWatch Logs** |
| **Deployment & IaC** | Local `.env` | **AWS SAM** (`template.yaml`, `samconfig.toml`) with `dev` & `prod` stacks |

### Request Flow

```mermaid
flowchart LR
    User["Browser / Client"] --> CF["Amazon CloudFront"]
    CF -- "Default (*) static HTML/CSS/JS" --> S3["Amazon S3 (Private Bucket via OAC)"]
    CF -- "/api/* & /view/*" --> APIGW["API Gateway (HTTP API v2)"]
    APIGW --> Lambda["AWS Lambda (Node.js + serverless-http)"]
    Lambda --> DDB["Amazon DynamoDB (5 Tables)"]
    Lambda --> CW["CloudWatch Logs"]
```

CloudFront sits in front of both origins on a single domain, keeping `API_BASE_URL = "/api"` same-origin with HTTPS end-to-end and no CORS preflight overhead in production.

---

## Project Structure

```text
Gaming_Tournamanets_AWS/
├── backend/
│   ├── src/
│   │   ├── config/           # Database client & table name config (db.js)
│   │   ├── controllers/      # Route handlers implementing business logic
│   │   ├── middlewares/      # Error handling & Joi validation
│   │   ├── models/           # Legacy Mongoose schemas (being replaced by DynamoDB)
│   │   ├── routes/           # Express API & SSR view endpoints
│   │   ├── services/         # Business logic & database access layer
│   │   ├── utils/            # ApiError & ApiResponse utilities
│   │   ├── views/            # Packaged EJS templates (tournament.ejs)
│   │   └── app.js            # Express app configuration
│   ├── lambda.js             # (Planned) serverless-http Lambda handler entrypoint
│   ├── server.js             # Local development Express entrypoint
│   ├── package.json          # Lean runtime deps (@aws-sdk/client-dynamodb, lib-dynamodb, serverless-http)
│   └── Uploading_data.js     # Legacy MongoDB mock data script
├── docs/
│   ├── aws-architecture.md         # Target CloudFront, S3, API Gateway, Lambda & IAM design
│   ├── dynamodb-schema.md          # 5-table DynamoDB schema, GSIs/LSIs & CSV migration
│   ├── lambda-api-migration.md     # Express -> serverless-http & service migration guide
│   ├── migration-checklist.md      # Phased AWS SAM deployment checklist (dev & prod)
│   └── backend-prep-and-cleanup.md # Pre-SAM cleanup & frontend/ removal guide
├── exports/                  # Exported MongoDB collections (CSV) for DynamoDB seeding
│   ├── users.csv             # 131 rows
│   ├── players.csv           # 131 rows
│   ├── tournaments.csv       # 12 rows
│   ├── registrations.csv     # 330 rows
│   └── scores.csv            # 329 rows
├── frontend/                 # Static assets to be synced to S3 (removed after S3 sync/backup)
├── template.yaml             # (Planned) AWS SAM infrastructure template
├── samconfig.toml            # (Planned) SAM dev & prod deployment profiles
└── README.md
```

---

## DynamoDB Data Model (5-Table Design)

All tables use **On-Demand (`PAY_PER_REQUEST`)** billing and environment-scoped hyphenated naming (`arena-bau-${Environment}-<entity>`):

| Table | Partition Key | Sort Key | Secondary Indexes |
| :--- | :--- | :--- | :--- |
| `arena-bau-${Environment}-users` | `userId` (`S`) | — | GSIs: `email-index`, `username-index` |
| `arena-bau-${Environment}-players` | `playerId` (`S`) | — | GSI: `email-index` |
| `arena-bau-${Environment}-tournaments` | `tournamentId` (`S`) | — | — |
| `arena-bau-${Environment}-registrations` | `tournamentId` (`S`) | `playerId` (`S`) | — |
| `arena-bau-${Environment}-scores` | `tournamentId` (`S`) | `playerId` (`S`) | LSI: `leaderboard-index` (`tournamentId`, `score`) |

Lambda receives table names via `USERS_TABLE`, `PLAYERS_TABLE`, `TOURNAMENTS_TABLE`, `REGISTRATIONS_TABLE`, and `SCORES_TABLE`.

---

## API & View Endpoints

| Route | Method | Purpose |
| :--- | :--- | :--- |
| `/api/auth/signup` | `POST` | Validate & create user + player account |
| `/api/players` | `GET`, `POST` | List players / create player |
| `/api/players/{id}` | `GET` | Fetch single player |
| `/api/tournaments` | `GET`, `POST` | List tournaments / create tournament |
| `/api/tournaments/{id}/register` | `POST` | Register player (capacity & duplicate checks) |
| `/api/tournaments/{id}/score` | `POST` | Submit player score (denormalizes player info) |
| `/api/tournaments/{id}/leaderboard` | `GET` | Fetch sorted tournament leaderboard |
| `/api/tournaments/{id}/player/{playerId}` | `GET` | Fetch specific player's rank and score |
| `/view/tournament/{id}` | `GET` | Render `tournament.ejs` SSR dashboard |

---

## Deployment Plan (`dev` & `prod` via AWS SAM)

- **Region:** `ap-southeast-2` (Sydney)
- **IAM Identity:** Deployment user `manav-dev` + dedicated Lambda execution role (`arena-bau-lambda-role`)
- **Environments:**
  - `dev` stack: `arena-bau-dev`
  - `prod` stack: `arena-bau-prod`

### High-Level Rollout Steps
1. **Backend Prep & Cleanup:** Preserve `tournament.ejs` in `backend/src/views/`, update `app.js`, and prepare lean Lambda dependencies in `backend/package.json` (see [docs/backend-prep-and-cleanup.md](docs/backend-prep-and-cleanup.md)).
2. **Backend Refactor:** Add `backend/lambda.js`, switch `backend/src/config/db.js`, `errorHandler.js`, services, and `viewRoutes.js` to DynamoDB (`@aws-sdk/lib-dynamodb`), and remove `mongoose` (see [docs/lambda-api-migration.md](docs/lambda-api-migration.md) and [docs/dynamodb-schema.md](docs/dynamodb-schema.md)).
3. **Infrastructure & Deploy:** Define `template.yaml` and `samconfig.toml`, then run:
   ```bash
   sam build
   sam deploy --config-env dev
   ```
4. **Seed Data & Sync Frontend:** Import `exports/*.csv` into the DynamoDB tables, sync static assets to the private S3 bucket, and invalidate CloudFront (`/*`):
   ```bash
   aws s3 sync frontend/ s3://<dev-frontend-bucket> --delete --exclude "src/*" --exclude "tournament.ejs" --exclude "package*.json" --exclude "tailwind.config.js"
   ```
5. **Verify & Promote:** Smoke-test the `dev` CloudFront URL and CloudWatch Logs, then deploy `prod` with `sam deploy --config-env prod` (see [docs/migration-checklist.md](docs/migration-checklist.md)).

---

## Local Development

### Prerequisites
- [Node.js](https://nodejs.org/) (v20+ recommended for Lambda parity)
- [AWS CLI v2](https://aws.amazon.com/cli/) and [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) configured with the `manav-dev` profile in `ap-southeast-2`

### Install & Run Backend Locally
```bash
cd backend
npm install
npm start
```

---

## Migration Documentation

- [AWS Target Architecture](docs/aws-architecture.md)
- [DynamoDB Schema & Data Migration](docs/dynamodb-schema.md)
- [Lambda & API Gateway Migration](docs/lambda-api-migration.md)
- [Backend Prep & Cleanup Guide](docs/backend-prep-and-cleanup.md)
- [AWS SAM Migration Checklist](docs/migration-checklist.md)

## Theme Disclaimer
Form Follows Function. Victory Follows The Form.
