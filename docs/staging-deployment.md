# Staging Deployment

Staging is a test environment. Validate it before releasing the application to customers.

## 1. PostgreSQL on Neon

1. Create a Neon account and a project named `sushi-staging`.
2. Select a region near the backend, such as AWS US East (Ohio) when available.
3. On the **Connect** screen, copy the PostgreSQL connection string. Use the URL with SSL and keep it private.
4. Do not add the connection string to project files, public messages, or commits.

Neon provides PostgreSQL only. The application handles authentication, business rules, and the API.

## 2. Backend on Render

1. Create a Render Blueprint from this repository and `render.yaml`.
2. Review the proposed resources before confirming. The Blueprint defines one web service on the free plan.
3. Set the requested environment variables. Use the Neon connection string for `DATABASE_URL` and the frontend's HTTPS origin for `CORS_ORIGINS`. The Blueprint may also prompt for `ADMIN_USERNAME` and `ADMIN_PASSWORD`; these values do not provision a deployed staff account.
4. Wait for deployment and check `https://<api>.onrender.com/health`.
5. Follow the [staff account guide](admin-security.md#production-account-setup) to provision a staging account after migrations are applied.

The start command runs Alembic migrations before starting the API. Render runs the catalog seed as the initial deployment hook. Subsequent deployments do not run that hook again. Do not rerun the seed on an edited catalog unless you intend to restore values from the seed data.

> The free plans are for staging. Before accepting real orders, choose production hosting and verify the backup and restore procedure.

## 3. Frontend on Vercel

1. Import the same repository into Vercel.
2. Set the **Root Directory** to `frontend`.
3. Set these variables in the Preview environment:
   - `API_URL=https://<api>.onrender.com`
   - `NEXT_PUBLIC_API_URL=https://<api>.onrender.com`
4. Deploy and copy the generated HTTPS URL.
5. Set `CORS_ORIGINS` in Render to that URL without a trailing slash.

Server-side rendering uses `API_URL`. The browser uses `NEXT_PUBLIC_API_URL` for cart, checkout, and dashboard requests.

## 4. Validation

Follow the [release checklist](release-checklist.md). Keep a record of:

- Frontend and API URLs
- Deployed commit
- CI result
- Phone or emulator used
- Issues found and how they were handled

Do not promote staging to production or create `v0.1.0` while mandatory checklist items are still open.
