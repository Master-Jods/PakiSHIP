# PakiSHIP

This repository is now split into two clear apps:

- [`frontend/`](/Users/jods/Downloads/pakiship-backend-minor-repo-main/frontend): Next.js frontend
- [`backend/`](/Users/jods/Downloads/pakiship-backend-minor-repo-main/backend): NestJS backend

## Architecture

PakiSHIP is organized around service-owned PostgreSQL schemas. Each service owns its
schema and API surface, while other service IDs are stored only as plain UUID values.

Current service schemas include `account`, `parcel`, `driver`, `location`,
`notifications`, `routing`, and `payment`. Tables may still have primary keys and
indexes, but the schema intentionally avoids relational constraints between tables. A
table can store columns such as `user_id`, `driver_id`, or `parcel_draft_id`, but
those columns are reference values only, not database-level relationships.

The original design source is available at:
https://www.figma.com/design/j5vmoQX9FcFtBRnnTzQE71/PakiSHIP

## Run The Frontend

```bash
npm install --prefix frontend
npm run frontend:dev
```

## Run The Backend

```bash
npm install --prefix backend
npm run backend:dev
```

## Frontend Env

Set this in [`frontend/.env.local`](/Users/jods/Downloads/pakiship-backend-minor-repo-main/frontend/.env.local):

```bash
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
```
  
