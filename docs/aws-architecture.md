# AWS Target Architecture — ARENA.BAU (`Gaming_Tournaments`)

This document defines the target AWS serverless architecture for migrating the **ARENA.BAU** platform from a monolithic Express + EJS + MongoDB Atlas setup to **CloudFront + S3 + API Gateway + AWS Lambda + DynamoDB**.

---

## 1. Current vs. Target Stack

| Layer | Current Setup | Target AWS Setup |
| :--- | :--- | :--- |
| **Static Frontend** | Served by Express (`express.static('../../frontend')`) | **Amazon S3** (private bucket) + **Amazon CloudFront** |
| **Server-Side Views** | Express + EJS (`GET /view/tournament/:id`) | **Lambda via API Gateway** (short-term) or converted to static HTML + API calls on S3 |
| **API & Business Logic** | Node.js / Express (`backend/src/`) on port `5000` | **Amazon API Gateway (HTTP API)** + **AWS Lambda** (Node.js 20.x/22.x) |
| **Database** | MongoDB Atlas (`Gaming` DB via Mongoose) | **Amazon DynamoDB** (`@aws-sdk/lib-dynamodb`) |
| **Logs & Monitoring** | Console stdout/stderr | **Amazon CloudWatch Logs** |
| **Deployment Identity** | Local `.env` | Single IAM User: **`manav-dev`** + dedicated **Lambda Execution Role** |

---

## 2. High-Level Request Flow

```mermaid
flowchart LR
    User["Browser / Client"] --> CF["Amazon CloudFront"]
    CF -- "Default (*) static HTML/CSS/JS" --> S3["Amazon S3 (Private Bucket via OAC)"]
    CF -- "/api/* & /view/*" --> APIGW["API Gateway (HTTP API)"]
    APIGW --> Lambda["AWS Lambda (Node.js)"]
    Lambda --> DDB["Amazon DynamoDB"]
    Lambda --> CW["CloudWatch Logs"]
```

### Why CloudFront Sits in Front of Both S3 and API Gateway
In `frontend/js/api.js`, the frontend calls the backend using a relative path:
```js
const API_BASE_URL = "/api";
```
Routing both static files (S3) and API endpoints (API Gateway) through **one CloudFront distribution** keeps the frontend and backend on the **same origin** (`https://<distribution-domain>`):
- No changes needed to `API_BASE_URL = "/api"`.
- Eliminates cross-origin (CORS) preflight overhead in production.
- Enforces HTTPS end-to-end.

---

## 3. CloudFront Distribution & Routing Design

Configure **two origins** on a single CloudFront distribution:

1. **S3 Origin (`s3-frontend`)**
   - Points to the S3 bucket containing `frontend/` assets (`index.html`, `signup.html`, `registration.html`, `public/output.css`, `js/*.js`).
   - Bucket remains **completely private** (Block All Public Access = ON).
   - Access granted strictly via **Origin Access Control (OAC)**.
   - Default Root Object: `index.html`.

2. **API Gateway Origin (`apigw-backend`)**
   - Points to the API Gateway HTTP API domain (`<api-id>.execute-api.<region>.amazonaws.com`).
   - Protocol policy: HTTPS only.

### Cache Behaviors (Ordered by Precedence)

| Path Pattern | Origin | Allowed Methods | Cache Policy | Origin Request Policy |
| :--- | :--- | :--- | :--- | :--- |
| `/api/*` | `apigw-backend` | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` | `CachingDisabled` | `AllViewerExceptHostHeader` |
| `/view/*` | `apigw-backend` | `GET, HEAD` | `CachingDisabled` | `AllViewerExceptHostHeader` |
| `Default (*)` | `s3-frontend` | `GET, HEAD` | `CachingOptimized` | N/A |

> **Note on `/view/*`:** Currently, `GET /view/tournament/:id` renders `frontend/tournament.ejs` server-side. Routing `/view/*` to API Gateway/Lambda preserves this behavior without breaking links from `index.html`. If `tournament.ejs` is later refactored into a static `tournament.html` that fetches via `/api/tournaments/:id`, the `/view/*` behavior can be removed.

---

## 4. API Gateway & Lambda Architecture

### API Gateway Choice: HTTP API (v2)
Use **API Gateway HTTP API** instead of REST API (v1):
- Lower cost and lower latency.
- Native Lambda proxy payload format (`2.0`).
- Built-in CORS configuration (useful for local frontend testing against the deployed API).

### Current Routes to Map

| Route | Method | Source File | Purpose |
| :--- | :--- | :--- | :--- |
| `/api/auth/signup` | `POST` | `authRoutes.js` | Validate & create user account |
| `/api/players` | `GET`, `POST` | `playerRoutes.js` | List players / create player |
| `/api/players/{id}` | `GET` | `playerRoutes.js` | Fetch single player |
| `/api/tournaments` | `GET`, `POST` | `tournamentRoutes.js` | List tournaments / create tournament |
| `/api/tournaments/{id}/register` | `POST` | `tournamentRoutes.js` | Register player in tournament |
| `/api/tournaments/{id}/score` | `POST` | `tournamentRoutes.js` | Submit player score |
| `/api/tournaments/{id}/leaderboard` | `GET` | `tournamentRoutes.js` | Fetch tournament leaderboard |
| `/api/tournaments/{id}/player/{playerId}` | `GET` | `tournamentRoutes.js` | Fetch specific player's rank/score |
| `/view/tournament/{id}` | `GET` | `viewRoutes.js` | Render `tournament.ejs` dashboard |

### Lambda Execution Model
Two options will be evaluated in `lambda-api-migration.md`:
- **Option A (Monolithic Express Lambda):** Wrap `backend/src/app.js` with `serverless-http` behind a catch-all `ANY /{proxy+}` route. Fastest migration; keeps Joi validation, `errorHandler`, and EJS rendering intact.
- **Option B (Split Handler Lambdas):** Separate Lambda functions per domain (`auth`, `players`, `tournaments`, `views`). Cleaner cold-start footprint and finer IAM scoping, but requires rewriting Express route/middleware wiring.

---

## 5. Database Layer (DynamoDB)

Replaces MongoDB Atlas (`Gaming` database) containing 5 collections:
- `users` (131 records)
- `players` (131 records)
- `tournaments` (12 records)
- `registrations` (330 records)
- `scores` (329 records)

Lambda functions will use **AWS SDK v3** (`@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb`) instead of Mongoose. Detailed partition keys, sort keys, GSIs, and CSV import steps will be defined in `dynamodb-schema.md`.

---

## 6. IAM Permissions & Security

There is **one IAM user** in the AWS account for development and deployment: **`manav-dev`**.

### 6.1 IAM User: `manav-dev` (Deployment & Operations)
`manav-dev` needs permissions to provision, deploy, and manage the stack (via AWS Console, AWS CLI, or SAM/CDK/Serverless):
- **S3:** Create/manage the frontend bucket and upload static files (`s3:*` on the project bucket).
- **CloudFront:** Create/update distributions, OACs, and cache invalidations (`cloudfront:*`).
- **API Gateway:** Create/update HTTP APIs, routes, stages, and integrations (`apigateway:*`).
- **Lambda:** Create/update functions, layers, and environment variables (`lambda:*`).
- **DynamoDB:** Create/update tables, GSIs, and run initial CSV data import (`dynamodb:*` on project tables).
- **CloudWatch Logs:** View Lambda execution logs (`logs:DescribeLogGroups`, `logs:GetLogEvents`, `logs:FilterLogEvents`).
- **IAM PassRole:** Required so `manav-dev` can attach the Lambda Execution Role when creating or updating Lambda functions:
  ```json
  {
    "Effect": "Allow",
    "Action": ["iam:PassRole", "iam:GetRole", "iam:CreateRole", "iam:AttachRolePolicy", "iam:PutRolePolicy"],
    "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/arena-bau-*"
  }
  ```

### 6.2 Lambda Execution Role (`arena-bau-lambda-role`)
AWS services do not run as `manav-dev` at runtime. Lambda assumes a dedicated **IAM Execution Role** (trusted principal: `lambda.amazonaws.com`) with least-privilege access:

1. **Logging (Managed Policy):**
   - `arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole` (allows writing to CloudWatch Logs).

2. **DynamoDB Access (Inline Policy, scoped to project table(s)):**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "dynamodb:GetItem",
           "dynamodb:PutItem",
           "dynamodb:UpdateItem",
           "dynamodb:DeleteItem",
           "dynamodb:Query",
           "dynamodb:Scan",
           "dynamodb:BatchGetItem",
           "dynamodb:BatchWriteItem"
         ],
         "Resource": [
           "arn:aws:dynamodb:<REGION>:<ACCOUNT_ID>:table/<TABLE_NAME>",
           "arn:aws:dynamodb:<REGION>:<ACCOUNT_ID>:table/<TABLE_NAME>/index/*"
         ]
       }
     ]
   }
   ```

### 6.3 S3 Bucket Policy (CloudFront OAC)
Only the CloudFront distribution is allowed to read objects from the private S3 bucket:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<FRONTEND_BUCKET_NAME>/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

---

## 7. Environment & Configuration Changes

- **Removed:** `MONGO_URI`, `PORT` (Lambda manages port/runtime).
- **Added (Lambda Environment Variables):**
  - `AWS_REGION` (automatically injected by Lambda runtime, or explicitly set for local dev)
  - `DYNAMODB_TABLE_NAME` (or individual table names if using multi-table design)
  - `NODE_ENV=production`
