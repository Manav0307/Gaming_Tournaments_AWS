# Migration Checklist (AWS SAM — `dev` & `prod`) — ARENA.BAU

This checklist outlines the step-by-step execution plan to deploy **ARENA.BAU** to **`ap-southeast-2`** using **AWS SAM**.

---

## 1. Why AWS SAM Fits This Stack

All components in the target architecture are **100% serverless**:
- **Frontend:** Amazon S3 + Amazon CloudFront
- **API & SSR:** Amazon API Gateway (HTTP API) + AWS Lambda
- **Database:** Amazon DynamoDB (On-Demand)

AWS SAM (`template.yaml`) is a superset of CloudFormation, so it natively supports `AWS::Serverless::Function` and `AWS::Serverless::HttpApi` alongside standard `AWS::DynamoDB::Table`, `AWS::S3::Bucket`, `AWS::CloudFront::OriginAccessControl`, and `AWS::CloudFront::Distribution` resources in one template.

---

## 2. Multi-Environment Strategy (`dev` & `prod` from One Stack Template)

- **Region:** `ap-southeast-2` (Sydney)
- **Single Template:** One `template.yaml` parameterized by `Environment` (`dev` or `prod`).
- **Two Isolated Stacks:**

| Setting | `dev` Environment | `prod` Environment |
| :--- | :--- | :--- |
| **Stack Name** | `arena-bau-dev` | `arena-bau-prod` |
| **Parameter** | `Environment=dev` | `Environment=prod` |
| **DynamoDB Tables** | `arena-bau-dev-users`, `...-players`, `...-tournaments`, `...-registrations`, `...-scores` | `arena-bau-prod-users`, `...-players`, `...-tournaments`, `...-registrations`, `...-scores` |
| **Lambda Function** | `arena-bau-dev-api` | `arena-bau-prod-api` |
| **S3 Bucket** | `arena-bau-dev-frontend-<account-id>` | `arena-bau-prod-frontend-<account-id>` |
| **CloudFront** | Separate `dev` distribution | Separate `prod` distribution |

Using `samconfig.toml` profiles (`[dev.deploy.parameters]` and `[prod.deploy.parameters]`), both environments deploy from the exact same `template.yaml` with zero code duplication.

---

## 3. Execution Checklist

### Phase 1: Local Tooling & IAM (`manav-dev`)
- [ ] Install **AWS CLI v2** and **AWS SAM CLI** locally.
- [ ] Configure AWS CLI profile for **`manav-dev`** with default region **`ap-southeast-2`**.
- [ ] Verify `manav-dev` has CloudFormation + SAM deployment permissions (in addition to S3, CloudFront, API Gateway, Lambda, DynamoDB, CloudWatch Logs, and `iam:PassRole` / `iam:CreateRole` for the Lambda execution role and SAM artifacts bucket).

### Phase 2: Backend Refactor (Lambda + DynamoDB)
*(Details in [lambda-api-migration.md](file:///c:/Users/Manav%20Motiramani/Desktop/Gaming_Tournaments/docs/lambda-api-migration.md) and [dynamodb-schema.md](file:///c:/Users/Manav%20Motiramani/Desktop/Gaming_Tournaments/docs/dynamodb-schema.md))*
- [ ] Add `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, and `serverless-http` to `backend/package.json`.
- [ ] Create `backend/lambda.js` exporting `handler = serverless(app)`.
- [ ] Update `backend/src/config/db.js` to export a singleton `DynamoDBDocumentClient` and table names from environment variables (`USERS_TABLE`, `PLAYERS_TABLE`, `TOURNAMENTS_TABLE`, `REGISTRATIONS_TABLE`, `SCORES_TABLE`).
- [ ] Update `backend/src/app.js` to disable `express.static` when `NODE_ENV=production` and ensure `views` resolves to the packaged `tournament.ejs`.
- [ ] Update `backend/src/middlewares/errorHandler.js` to remove `mongoose` and handle DynamoDB errors.
- [ ] Refactor `authService.js`, `playerService.js`, `tournamentService.js`, and `viewRoutes.js` to use DynamoDB commands (preserving `_id` in responses for frontend compatibility).
- [ ] Remove `mongoose` from `backend/package.json`.

### Phase 3: AWS SAM Template (`template.yaml` + `samconfig.toml`)
- [ ] Create `template.yaml` at the project root with:
  - `Parameters`: `Environment` (`AllowedValues: [dev, prod]`).
  - **5 DynamoDB Tables** (`BillingMode: PAY_PER_REQUEST`) with GSIs/LSIs as defined in `dynamodb-schema.md`.
  - **HTTP API (`AWS::Serverless::HttpApi`)** with `$default` stage and CORS config.
  - **Lambda Function (`AWS::Serverless::Function`)** (`nodejs20.x`/`nodejs22.x`, `arm64`, `256 MB`, `10s` timeout) with `USERS_TABLE`..`SCORES_TABLE` env vars and DynamoDB CRUD/Query/Scan IAM policies.
  - **S3 Bucket** (private, Block Public Access enabled) + **CloudFront OAC** + **S3 Bucket Policy**.
  - **CloudFront Distribution** with `/api/*` and `/view/*` -> HTTP API, and `*` -> S3.
  - `Outputs`: CloudFront URL, API Gateway URL, S3 Bucket Name, and Table Names.
- [ ] Create `samconfig.toml` with `[dev.deploy.parameters]` (`stack_name = "arena-bau-dev"`, `region = "ap-southeast-2"`) and `[prod.deploy.parameters]` (`stack_name = "arena-bau-prod"`, `region = "ap-southeast-2"`).

### Phase 4: Deploy `dev` Stack
- [ ] Run `sam build` to package the Lambda function and production `node_modules`.
- [ ] Run `sam deploy --config-env dev` to create the `arena-bau-dev` stack in `ap-southeast-2`.
- [ ] Note the stack `Outputs` (CloudFront domain, `dev` S3 bucket name, `dev` DynamoDB table names).

### Phase 5: Seed `dev` Database & Upload Frontend
- [ ] Run a one-time CSV import script against `arena-bau-dev-*` tables using:
  - `exports/users.csv`
  - `exports/players.csv`
  - `exports/tournaments.csv`
  - `exports/registrations.csv`
  - `exports/scores.csv`
- [ ] Upload static frontend assets to the `dev` S3 bucket:
  ```bash
  aws s3 sync frontend/ s3://<dev-frontend-bucket> --delete --exclude "src/*" --exclude "tournament.ejs" --exclude "package*.json" --exclude "tailwind.config.js"
  ```
- [ ] Create a CloudFront cache invalidation (`/*`) on the `dev` distribution.

### Phase 6: Verify `dev` End-to-End
Open the `dev` CloudFront URL (`https://<dev-cloudfront-domain>`) and test:
- [ ] Landing page (`index.html`) loads player/tournament counts and tournament dropdown.
- [ ] `POST /api/auth/signup` creates a user + player.
- [ ] `POST /api/players` and `GET /api/players` work.
- [ ] `GET /view/tournament/:id` renders `tournament.ejs` with live counts.
- [ ] `POST /api/tournaments/:id/register` enforces capacity and duplicate checks.
- [ ] `POST /api/tournaments/:id/score` and `GET /api/tournaments/:id/leaderboard` return sorted scores with player details.
- [ ] Check CloudWatch Logs (`/aws/lambda/arena-bau-dev-api`) for any warnings or errors.

### Phase 7: Deploy & Verify `prod` Stack
- [ ] Run `sam deploy --config-env prod` to create `arena-bau-prod` in `ap-southeast-2`.
- [ ] Seed `arena-bau-prod-*` DynamoDB tables from `exports/*.csv`.
- [ ] Sync `frontend/` static files to the `prod` S3 bucket and invalidate the `prod` CloudFront cache.
- [ ] Run smoke tests against `https://<prod-cloudfront-domain>` and confirm CloudWatch Logs are clean.
