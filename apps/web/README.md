# Resume Optimizer Web

The frontend for Resume Optimizer is a statically exported Next.js application. It provides Firebase authentication, master-resume management, ATS and job-description analysis, reviewable AI editing, live PDF preview, layout controls, and PDF export.

See the [root README](../../README.md) for the complete product overview, architecture, local setup, testing, and deployment instructions.

## Run Locally

```bash
npm ci
cp ../../dev/env/resume-optimizer/web.env.local.example ../../dev/env/resume-optimizer/web.env.local
ln -s ../../dev/env/resume-optimizer/web.env.local .env.local
npm run dev
```

Open `http://localhost:3000`. The local API base URL is read from `.env.local`.

## Validate

```bash
npm run lint
npm run build
```

The production build is statically exported to `out/` and deployed through the repository's Firebase Hosting configuration.
