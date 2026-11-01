# OpsPilot AI

Turns noisy monitoring alerts into a single incident, with an AI-written summary, a likely root cause and suggested fixes that a person approves before anything runs.

**Who it's for:** on-call engineers and small DevOps teams who get the same alert dozens of times and spend the first half of an incident working out what is actually wrong.

**Status:** personal project. The alert pipeline, AI analysis, approvals and dashboard are built. See [ROADMAP.md](./ROADMAP.md) for the work ahead.

## What it does

1. **Ingests alerts** through the REST API or from Datadog and CloudWatch webhooks.
2. **Deduplicates** repeats within a time window, using Redis and PostgreSQL.
3. **Groups** related alerts into incidents.
4. **Analyses** each incident with the OpenAI API to produce a summary, root cause and fix suggestions.
5. **Asks a person** to approve or reject each suggested action. Nothing runs without approval.
6. **Reports** through a React dashboard, metrics and Slack notifications.

Accounts belong to organisations, and data is scoped per organisation. Every route requires a JWT unless it is explicitly marked public.

> **Approved actions run as shell commands on the server.** The commands come from an LLM, so review each one before approving it, and only run this in an environment where that is acceptable.

## Built with

- **Backend:** NestJS, TypeScript, TypeORM, BullMQ
- **Data:** PostgreSQL, Redis
- **AI:** OpenAI API
- **Frontend:** React, Vite, Tailwind CSS
- **Integrations:** Datadog, AWS CloudWatch, Slack, Firebase Auth (optional)
- **Delivery:** Docker, GitHub Actions, Railway, Vercel

## Run it locally

You need Node.js 22 and Docker.

```bash
npm install
cp .env.example .env        # set JWT_SECRET and OPENAI_API_KEY
docker compose up -d postgres redis
npm run build
npm run start:dev           # http://localhost:3000
```

Migrations run on startup unless `RUN_MIGRATIONS=false`.

Dashboard, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

### Send a test alert

```bash
TOKEN=$(curl -s -X POST http://localhost:3000/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo User","email":"demo@example.com","password":"change-me-123","organizationName":"Demo Org"}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).accessToken')

curl -X POST http://localhost:3000/alerts \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"[API_SERVICE] High latency detected","service":"api_service","severity":"high"}'
```

`scripts/send_test_alerts.sh` sends a batch so you can watch deduplication and grouping work.

## Test

```bash
npm test
npm run lint
```

## Configuration

`.env.example` lists every setting with a comment. Slack and Firebase are optional, and the app starts without them.

## Deploy

See [RAILWAY_SETUP.md](./RAILWAY_SETUP.md) for Railway, or build the image directly:

```bash
docker build -f docker/Dockerfile -t opspilot .
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE)
