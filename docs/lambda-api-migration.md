# Lambda & API Gateway Migration — ARENA.BAU

This document details how to adapt the existing Express backend (`backend/`) to run on **AWS Lambda** behind **Amazon API Gateway (HTTP API)**.

---

## 1. Migration Strategy: `serverless-http` vs. Split Lambdas

| Approach | Pros | Cons |
| :--- | :--- | :--- |
| **Option A: Single Express Lambda (`serverless-http`)** *(Recommended first step)* | Keeps all routes, Joi validation (`middlewares/validate.js`), `errorHandler.js`, `ApiResponse`/`ApiError`, and EJS SSR (`viewRoutes.js`) working with minimal changes. | Slightly larger deployment zip; all routes share one function timeout/memory setting. |
| **Option B: Per-Route / Per-Domain Lambdas** | Smaller individual bundles; finer-grained CloudWatch metrics and IAM policies per function. | Requires rewriting Express routing, middleware chaining, and EJS rendering into raw Lambda handlers. |

**Recommendation:** Start with **Option A (`serverless-http`)** to complete the MongoDB -> DynamoDB + AWS migration cleanly, then split hot routes later if needed.

---

## 2. Package & Dependency Changes (`backend/package.json`)

- **Add:**
  - `@aws-sdk/client-dynamodb`
  - `@aws-sdk/lib-dynamodb`
  - `serverless-http`
- **Remove (after Mongoose code is replaced):**
  - `mongoose`
- **Keep:**
  - `express`, `cors`, `ejs`, `joi`
  - `dotenv` (optional: used only for local development; Lambda injects environment variables directly)

---

## 3. Structural & Code Changes Required

### 3.1 New Lambda Entrypoint (`backend/lambda.js`)
Lambda does not call `app.listen()` or `connectDB()`. Create a dedicated entrypoint that wraps `backend/src/app.js`:
```js
const serverless = require('serverless-http');
const app = require('./src/app');

module.exports.handler = serverless(app);
```
Keep `backend/server.js` only if you want to run Express locally during development.

### 3.2 Database Client (`backend/src/config/db.js`)
Replace Mongoose connection logic with a **singleton `DynamoDBDocumentClient`** initialized at module scope (reused across warm Lambda invocations):
- Uses `@aws-sdk/client-dynamodb` (`DynamoDBClient`) and `@aws-sdk/lib-dynamodb` (`DynamoDBDocumentClient.from(client)`).
- Reads `AWS_REGION` from the Lambda runtime environment.
- Exports table name constants from environment variables (e.g., `USERS_TABLE`, `PLAYERS_TABLE`, `TOURNAMENTS_TABLE`, `REGISTRATIONS_TABLE`, `SCORES_TABLE` with sensible defaults).

### 3.3 Express App (`backend/src/app.js`)
1. **Static files:** In production, **S3 + CloudFront** serves `frontend/`. Guard `express.static(...)` so it only runs in local development:
   ```js
   if (process.env.NODE_ENV !== 'production') {
     app.use(express.static(path.join(__dirname, '../../frontend')));
   }
   ```
2. **EJS Views (`tournament.ejs`):** `app.set('views', ...)` currently points to `../../frontend`. When packaging the Lambda zip, ensure `frontend/tournament.ejs` is bundled (e.g., copied into `backend/views/tournament.ejs` or included in the zip) and `app.set('views', ...)` resolves to that packaged path.

### 3.4 Error Handler (`backend/src/middlewares/errorHandler.js`)
Currently line 7 references Mongoose directly:
```js
const statusCode = error.statusCode || error instanceof require('mongoose').Error ? 400 : 500;
```
**Change required:**
- Remove `require('mongoose').Error`.
- Handle DynamoDB SDK errors explicitly:
  - `ConditionalCheckFailedException` -> `400` (or `409` for duplicate registration/user).
  - `ValidationException` -> `400`.
  - Default fallback -> `error.statusCode || 500`.

---

## 4. Service-by-Service Migration Mapping

### 4.1 `backend/src/services/authService.js`
- **Current behavior:**
  - `User.findOne({ $or: [{ email }, { username }] })`
  - Creates `User` and `Player` records.
  - *(Note: current code has a missing `await` on `User.create(userData)` and `Player.create(playerData)` — add `await` during migration so errors are caught properly.)*
- **DynamoDB replacement:**
  - Run two `QueryCommand`s in parallel (`Promise.all`) against `arena_bau_users` GSIs `email-index` and `username-index`.
  - If either returns an item, throw `ApiError(400, 'Username or Email already taken')`.
  - Generate `id = crypto.randomUUID()`.
  - `await` `PutCommand` on `arena_bau_users` and `PutCommand` on `arena_bau_players`.

### 4.2 `backend/src/services/playerService.js`
- `createPlayer(playerBody)`:
  - `QueryCommand` on `arena_bau_players` (`email-index`) -> throw `400` if found.
  - `PutCommand` with `playerId: crypto.randomUUID()`.
- `getPlayers()`:
  - `ScanCommand` on `arena_bau_players`.
- `getPlayerById(id)`:
  - `GetCommand` on `arena_bau_players` with `Key: { playerId: id }` -> throw `404` if `!Item`.

### 4.3 `backend/src/services/tournamentService.js`
- `createTournament(tournamentBody)`:
  - `PutCommand` on `arena_bau_tournaments` with `tournamentId: crypto.randomUUID()` and `date: tournamentBody.date || new Date().toISOString()`.
- `getTournaments()`:
  - `ScanCommand` on `arena_bau_tournaments`.
- `registerPlayer(tournamentId, playerId)`:
  - `GetCommand` on `arena_bau_tournaments` (`404` if missing) and `GetCommand` on `arena_bau_players` (`404` if missing).
  - `GetCommand` on `arena_bau_registrations` (`{ tournamentId, playerId }`) -> throw `400 'Duplicate registration'` if exists.
  - `QueryCommand` on `arena_bau_registrations` (`tournamentId = :tid`, `Select: "COUNT"`) -> throw `400 'Tournament full'` if `Count >= tournament.maxPlayers`.
  - `PutCommand` on `arena_bau_registrations` with `ConditionExpression: "attribute_not_exists(playerId)"` to prevent race conditions.
- `submitScore(tournamentId, playerId, score)`:
  - Validate `score >= 0`, tournament exists, player exists, and registration exists in `arena_bau_registrations`.
  - `PutCommand` on `arena_bau_scores` with `{ tournamentId, playerId, score, playerName: player.name, playerEmail: player.email, playerCountry: player.country }`.
- `getLeaderboard(tournamentId)`:
  - `QueryCommand` on `arena_bau_scores` using `IndexName: "leaderboard-index"`, `KeyConditionExpression: "tournamentId = :tid"`, `ScanIndexForward: false`.
  - Map denormalized `playerName`, `playerEmail`, `playerCountry` into the `playerId: { _id, name, email, country }` shape expected by the frontend.
- `getPlayerRank(tournamentId, playerId)`:
  - Reuse `getLeaderboard(tournamentId)`, find index by `playerId`, return `{ rank: index + 1, score }`.

### 4.4 `backend/src/routes/viewRoutes.js` (`GET /view/tournament/:id`)
- Replace `Tournament.findById` -> `GetCommand` on `arena_bau_tournaments`.
- Replace `Registration.countDocuments({ tournamentId })` -> `QueryCommand` with `Select: "COUNT"`.
- Replace `Player.countDocuments({})` -> `ScanCommand` with `Select: "COUNT"`.
- Replace `Player.aggregate([{ $sample: { size: 4 } }])` -> `ScanCommand` on `arena_bau_players` and pick 4 random elements in JavaScript.

---

## 5. API Gateway HTTP API Configuration

Create an **HTTP API** in API Gateway with a single Lambda proxy integration (`arena-bau-api`):

- **Routes:**
  - `ANY /api/{proxy+}` -> `arena-bau-api`
  - `GET /view/{proxy+}` -> `arena-bau-api`
- **Payload Format:** `2.0` (supported natively by `serverless-http`).
- **Stage:** `$default` (auto-deploy enabled, avoids stage prefix `/prod` mismatch with `/api/...` paths).
- **CORS (for local frontend testing):**
  - Allow origins: `http://localhost:5500`, `http://127.0.0.1:5500`, or `*` during dev.
  - Allow methods: `GET, POST, PUT, PATCH, DELETE, OPTIONS`.
  - Allow headers: `Content-Type, Authorization`.

---

## 6. Lambda Packaging & Runtime Settings

- **Runtime:** `nodejs20.x` or `nodejs22.x`
- **Architecture:** `arm64` (Graviton2 — lower cost, faster cold starts)
- **Memory:** `256 MB` (sufficient for Express + EJS + DynamoDB SDK)
- **Timeout:** `10 seconds`
- **Bundle Contents:**
  - `backend/lambda.js`
  - `backend/src/**`
  - `backend/node_modules/**` (production dependencies only via `npm ci --omit=dev`)
  - `frontend/tournament.ejs` (if keeping `/view/tournament/:id` SSR)
