# Copied Project Prep & `frontend/` Removal Guide — ARENA.BAU

Follow these steps **in order** inside your copied project folder before deploying with AWS SAM and deleting `frontend/`.

---

## Step 1: Preserve `tournament.ejs` Inside `backend/` (Do This First!)

`backend/src/routes/viewRoutes.js` renders `tournament.ejs` server-side for `GET /view/tournament/:id`. If you delete `frontend/` before moving this file, SSR and `sam build` will break.

1. Create `backend/src/views/`.
2. Copy `frontend/tournament.ejs` -> `backend/src/views/tournament.ejs`.

---

## Step 2: Update `backend/src/app.js`

Remove all references to `../../frontend`:

1. Update the EJS views path (line 12):
   ```js
   app.set('views', path.join(__dirname, 'views'));
   ```
2. Remove the static file middleware (line 19), since CloudFront + S3 will serve all static assets:
   ```js
   // Remove this line:
   // app.use(express.static(path.join(__dirname, '../../frontend')));
   ```

---

## Step 3: Clean Up `backend/package.json` for Lean Lambda Packaging

`backend/src/` does not import `faker` or `@faker-js/faker` (they are only used by `Uploading_data.js`). Leaving them in `dependencies` bloats the Lambda deployment zip.

1. Move `@faker-js/faker` and `faker` from `dependencies` to `devDependencies` (or remove them if you won't run `Uploading_data.js` in the copied folder).
2. Add the AWS runtime dependencies to `dependencies`:
   - `@aws-sdk/client-dynamodb`
   - `@aws-sdk/lib-dynamodb`
   - `serverless-http`
3. Remove `mongoose` once the service layer is switched to DynamoDB.
4. Run `npm install` inside `backend/` to refresh `package-lock.json`.

---

## Step 4: Standardize Multi-Table Naming & IAM Scope

When writing `template.yaml` and `backend/src/config/db.js`:
- Use consistent hyphenated names for all 5 DynamoDB tables:
  - `arena-bau-${Environment}-users`
  - `arena-bau-${Environment}-players`
  - `arena-bau-${Environment}-tournaments`
  - `arena-bau-${Environment}-registrations`
  - `arena-bau-${Environment}-scores`
- Pass them to Lambda via environment variables (`USERS_TABLE`, `PLAYERS_TABLE`, `TOURNAMENTS_TABLE`, `REGISTRATIONS_TABLE`, `SCORES_TABLE`).
- In the Lambda execution role's DynamoDB IAM policy, grant access to all 5 table ARNs and their index ARNs (`arn:aws:dynamodb:ap-southeast-2:<ACCOUNT_ID>:table/arena-bau-${Environment}-*` and `.../index/*`).

---

## Step 5: Sync or Back Up Static Assets Before Deleting `frontend/`

Make sure you don't lose the static files needed for the `dev` and `prod` S3 buckets (`index.html`, `signup.html`, `registration.html`, `public/output.css`, `js/*.js`):
- **Option A:** Keep the original `Gaming_Tournaments/frontend/` folder untouched and upload to S3 from there.
- **Option B:** Deploy the `dev` stack first, run `aws s3 sync frontend/ s3://<dev-frontend-bucket> ...` from the copied folder, and only delete `frontend/` afterward.

---

## Step 6: Delete `frontend/` Safely

Before deleting `frontend/`, verify:
- [ ] `backend/src/views/tournament.ejs` exists.
- [ ] `backend/src/app.js` has `app.set('views', path.join(__dirname, 'views'))` and no `express.static(...)` line.
- [ ] You still have access to the static `frontend/` files (in S3 or in your original folder).

Then delete the `frontend/` folder from the copied project and proceed with `sam build` and `sam deploy --config-env dev`.
