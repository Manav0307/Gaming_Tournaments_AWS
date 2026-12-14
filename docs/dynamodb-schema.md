# DynamoDB Schema & Data Migration — ARENA.BAU

This document defines the Amazon DynamoDB table design replacing the MongoDB Atlas `Gaming` database, mapped directly to the existing access patterns in `backend/src/services/` and `backend/src/routes/viewRoutes.js`.

---

## 1. Design Choice: Multi-Table vs. Single-Table

This plan uses a **5-table design** (one table per domain entity: `Users`, `Players`, `Tournaments`, `Registrations`, `Scores`).

**Why multi-table fits this project:**
- Matches the 5 existing Mongoose models (`User`, `Player`, `Tournament`, `Registration`, `Score`) and the 5 exported CSV files in `exports/`.
- Simpler to query, inspect in the AWS Console, and seed from CSVs.
- Billing mode: **On-Demand (`PAY_PER_REQUEST`)** — zero idle cost and no capacity planning needed for low/spiky traffic.

---

## 2. Table Definitions & Access Patterns

### 2.1 `arena_bau_users` (replaces `users` collection — 131 rows)

| Key / Index | Attribute | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Partition Key (PK)** | `userId` | `S` (String) | Unique user ID (preserves MongoDB `_id` for migrated rows; `crypto.randomUUID()` for new users) |
| **GSI: `email-index`** | `email` (PK) | `S` | Check duplicate email during `signup` |
| **GSI: `username-index`** | `username` (PK) | `S` | Check duplicate username during `signup` |

**Attributes:** `userId`, `username`, `email`, `country`, `password`

**Access Patterns:**
- `authService.signup`:
  1. `QueryCommand` on `email-index` (`email = :email`, `Limit: 1`)
  2. `QueryCommand` on `username-index` (`username = :username`, `Limit: 1`)
  3. If neither exists, `PutCommand` to `arena_bau_users`.

---

### 2.2 `arena_bau_players` (replaces `players` collection — 131 rows)

| Key / Index | Attribute | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Partition Key (PK)** | `playerId` | `S` | Unique player ID (preserves MongoDB `_id` for migrated rows; `crypto.randomUUID()` for new players) |
| **GSI: `email-index`** | `email` (PK) | `S` | Check duplicate email during `createPlayer` |

**Attributes:** `playerId`, `name`, `email`, `country`

**Access Patterns:**
- `playerService.createPlayer`: `QueryCommand` on `email-index` -> if empty, `PutCommand`.
- `playerService.getPlayers`: `ScanCommand` (131 items fits in a single 1 MB DynamoDB page).
- `playerService.getPlayerById(id)`: `GetCommand` with `Key: { playerId: id }`.
- `viewRoutes.js` (`GET /view/tournament/:id`):
  - **Total players count:** `ScanCommand` with `Select: "COUNT"`.
  - **4 random players** (replaces MongoDB `$sample`): `ScanCommand` returning items, then select 4 random items in Node.js.

---

### 2.3 `arena_bau_tournaments` (replaces `tournaments` collection — 12 rows)

| Key / Index | Attribute | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Partition Key (PK)** | `tournamentId` | `S` | Unique tournament ID (preserves MongoDB `_id` for migrated rows; `crypto.randomUUID()` for new tournaments) |

**Attributes:** `tournamentId`, `name`, `maxPlayers` (`N`), `date` (`S`, ISO-8601 timestamp)

**Access Patterns:**
- `tournamentService.getTournaments`: `ScanCommand` (12 items).
- `tournamentService.createTournament`: `PutCommand` (default `date` to `new Date().toISOString()` if omitted, matching Mongoose schema requirements).
- `Tournament.findById(id)` (used in `registerPlayer`, `submitScore`, `viewRoutes.js`): `GetCommand` with `Key: { tournamentId: id }`.

---

### 2.4 `arena_bau_registrations` (replaces `registrations` collection — 330 rows)

| Key / Index | Attribute | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Partition Key (PK)** | `tournamentId` | `S` | Tournament identifier |
| **Sort Key (SK)** | `playerId` | `S` | Player identifier |

**Attributes:** `tournamentId`, `playerId`, `registrationId` (optional, preserves CSV `_id`), `createdAt` (`S`)

**Why composite `(tournamentId, playerId)`:**
- Enforces uniqueness per `(tournamentId, playerId)` natively at the database level.
- Eliminates the need for a separate GSI to check duplicates or count registrations.

**Access Patterns:**
- `tournamentService.registerPlayer`:
  1. Check duplicate: `GetCommand` on `{ tournamentId, playerId }` (or use `ConditionExpression: "attribute_not_exists(playerId)"` on `PutCommand`).
  2. Check capacity: `QueryCommand` with `KeyConditionExpression: "tournamentId = :tid"` and `Select: "COUNT"`, then compare `Count >= tournament.maxPlayers`.
  3. Insert: `PutCommand` with `{ tournamentId, playerId, createdAt }`.
- `tournamentService.submitScore`:
  - Verify registration: `GetCommand` on `{ tournamentId, playerId }`.
- `viewRoutes.js` (`GET /view/tournament/:id`):
  - `registeredCount`: `QueryCommand` with `KeyConditionExpression: "tournamentId = :tid"` and `Select: "COUNT"`.

---

### 2.5 `arena_bau_scores` (replaces `scores` collection — 329 rows)

| Key / Index | Attribute | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Partition Key (PK)** | `tournamentId` | `S` | Tournament identifier |
| **Sort Key (SK)** | `playerId` | `S` | Player identifier |
| **LSI: `leaderboard-index`** | `tournamentId` (PK), `score` (SK, `N`) | `S` / `N` | Query tournament scores pre-sorted by `score` |

> **Note:** An **LSI (Local Secondary Index)** must be defined **at table creation time** (it cannot be added to an existing table later). Alternatively, a **GSI** with the same `(tournamentId, score)` keys can be added anytime.

**Attributes:** `tournamentId`, `playerId`, `score` (`N`), `playerName` (`S`), `playerEmail` (`S`), `playerCountry` (`S`)

**Handling `.populate('playerId', 'name email country')`:**
DynamoDB does not support server-side joins. Two options:
1. **Recommended — Denormalize on Write:** Store `playerName`, `playerEmail`, and `playerCountry` on the score item when `submitScore` runs (you already fetch the `Player` record during `submitScore` validation!).
2. **Alternative — BatchGet on Read:** Query `Scores`, then call `BatchGetCommand` on `arena_bau_players` for the unique `playerId`s.

**Access Patterns:**
- `tournamentService.submitScore`:
  - `PutCommand` (or `UpdateCommand`) on `{ tournamentId, playerId }` sets `score` (overwrites if player already has a score, matching current upsert behavior).
- `tournamentService.getLeaderboard(tournamentId)`:
  - `QueryCommand` on `IndexName: "leaderboard-index"`, `KeyConditionExpression: "tournamentId = :tid"`, `ScanIndexForward: false` (descending order).
- `tournamentService.getPlayerRank(tournamentId, playerId)`:
  - `QueryCommand` on `leaderboard-index` (`ScanIndexForward: false`) -> find `playerId` position -> `rank = index + 1`.

---

## 3. Preserving Frontend API Compatibility (`_id` vs `playerId` / `tournamentId`)

Existing frontend scripts and `tournament.ejs` may expect MongoDB's `_id` field in JSON responses. To avoid breaking frontend code during the database swap:
- Keep the existing 24-character hex `_id` values from `exports/*.csv` as `userId` / `playerId` / `tournamentId` for migrated records.
- In the service/controller layer, include `_id` in returned objects (e.g., `_id: item.tournamentId`) until the frontend is updated.

---

## 4. Migrating Existing Data from `exports/*.csv`

The current MongoDB data is already exported in `exports/`:
- `exports/users.csv` (131 rows) -> `arena_bau_users`
- `exports/players.csv` (131 rows) -> `arena_bau_players`
- `exports/tournaments.csv` (12 rows) -> `arena_bau_tournaments`
- `exports/registrations.csv` (330 rows) -> `arena_bau_registrations`
- `exports/scores.csv` (329 rows) -> `arena_bau_scores`

**Import Strategy (one-time Node.js seed script):**
1. Create all 5 DynamoDB tables (with GSIs/LSIs) first.
2. Read each CSV, map `_id` -> `userId` / `playerId` / `tournamentId`, and convert numeric fields (`maxPlayers`, `score`) with `Number(...)`.
3. For `scores.csv`, join against `players.csv` in memory during the import script to populate `playerName`, `playerEmail`, and `playerCountry`.
4. Write items using `BatchWriteCommand` in chunks of **25 items** (DynamoDB's batch limit), retrying any `UnprocessedItems`.
