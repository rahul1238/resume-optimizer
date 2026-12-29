# Resume Optimizer

Resume Optimizer is a production-oriented, AI-assisted resume tailoring platform. It lets users maintain comprehensive master resumes, compare them with job descriptions, review evidence-backed improvements, and export polished ATS-friendly PDFs without modifying the original source or inventing experience.

## What It Does

- Uploads and parses PDF or DOCX resumes, including embedded professional links.
- Stores multiple reusable master resumes with optional titles and tags.
- Prevents duplicate uploads using content hashing.
- Performs a deterministic, generic ATS-readiness scan.
- Analyses job descriptions and reports match score, covered keywords, missing keywords, strengths, and gaps.
- Generates section-by-section resume improvements using Gemini while keeping claims grounded in the source resume.
- Supports reviewable AI bullet rewriting, prioritization, consolidation, and expansion within the selected role or project.
- Highlights proposed changes before they are applied.
- Preserves role and project boundaries so unrelated experience is not merged.
- Provides a live PDF preview with Classic, Compact, and Technical ATS template presets.
- Lets users adjust page format, fonts, font sizes, margins, line spacing, and section spacing without deleting content to meet a page target.
- Saves tailored resumes with company, role, application date, revision, and source-resume metadata.
- Exports the current draft as a LaTeX-generated PDF with a recruiter-friendly filename.

## Architecture

```mermaid
flowchart LR
    U["Next.js web app"] -->|"Firebase ID token + REST"| A["FastAPI API"]
    U --> FA["Firebase Authentication"]
    A --> FA
    A --> FS["Cloud Firestore"]
    A --> R2["Cloudflare R2"]
    A --> G["Google Gemini"]
    A --> T["Tectonic / LaTeX"]
    T --> P["ATS-friendly PDF"]
```

The backend follows route, service, repository, parser, and provider boundaries. AI access is isolated behind a provider interface so additional LLM providers can be introduced without coupling the application workflow to Gemini.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Firebase Web SDK, Lucide React |
| Backend | Python 3.11+, FastAPI, Pydantic, Uvicorn |
| AI | Google Gemini with configurable fallback models and provider abstraction |
| Resume processing | PyMuPDF, python-docx, LaTeX, Tectonic |
| Authentication | Firebase Authentication and server-side ID-token verification |
| Persistence | Cloud Firestore |
| Object storage | Cloudflare R2 through its S3-compatible API and boto3 |
| Testing and quality | pytest, Ruff, ESLint, TypeScript, Next.js production builds |
| DevOps | Docker multi-stage builds, Jenkins, Trivy, Render, Firebase Hosting |

## Repository Structure

```text
.
|-- apps
|   |-- api                 # FastAPI backend, services, repositories, and tests
|   `-- web                 # Next.js frontend
|-- docs/deployment         # Environment and deployment guides
|-- dev/env/resume-optimizer # Local environment files and tracked templates
|-- scripts                 # Deployment automation and tests
|-- Jenkinsfile             # CI/CD pipeline
|-- firebase.json           # Static web-hosting configuration
`-- render.yaml             # Render API service blueprint
```

## Local Development

### Prerequisites

- Python 3.11 or newer
- Node.js 22 LTS and npm
- A Firebase project with Authentication and Firestore enabled
- A Cloudflare R2 bucket
- A Google AI Studio API key
- [Tectonic](https://tectonic-typesetting.github.io/) for local PDF generation

On macOS, install Tectonic with:

```bash
brew install tectonic
```

### 1. Configure the API

```bash
cd apps/api
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp ../../dev/env/resume-optimizer/api.env.example ../../dev/env/resume-optimizer/api.env
cp ../../dev/env/resume-optimizer/api.env .env
```

Fill in the Firebase, R2, Gemini, and CORS values in `dev/env/resume-optimizer/api.env`, then copy it to `apps/api/.env` again. Use a local Firebase service-account path or the JSON environment value; never commit credentials.

Start the API from `apps/api`:

```bash
uvicorn app.main:app --reload --port 8000
```

Useful endpoints:

- API documentation: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/api/v1/health/`

### 2. Configure the web app

```bash
cd apps/web
npm ci
cp ../../dev/env/resume-optimizer/web.env.local.example ../../dev/env/resume-optimizer/web.env.local
cp ../../dev/env/resume-optimizer/web.env.local .env.local
npm run dev
```

Add the Firebase web-app configuration to `dev/env/resume-optimizer/web.env.local` and set `NEXT_PUBLIC_API_BASE_URL=http://localhost:8000`. Copy it to `apps/web/.env.local` again, then open `http://localhost:3000`.

Both filled files in `dev/env/resume-optimizer/` are ignored by Git. Back them up in a secure location before deleting this checkout; GitHub will contain only the templates. A service-account JSON file stored outside this repository needs its own backup. To restore from a fresh clone, copy the backed-up files to `dev/env/resume-optimizer/`, then run:

```bash
cp dev/env/resume-optimizer/api.env apps/api/.env
cp dev/env/resume-optimizer/web.env.local apps/web/.env.local
```

Install dependencies as above and start each app. The `output/` directory contains project demo and publishing artifacts; generated caches and `tmp/` files are excluded from Git.

## Quality Checks

Run backend checks from `apps/api`:

```bash
ruff check app tests
pytest -q
```

Run frontend checks from the repository root:

```bash
npm --prefix apps/web run lint
npm --prefix apps/web run build
```

To test the same API image shape used in production:

```bash
docker build --platform linux/amd64 --target test \
  -t resume-optimizer-api:test apps/api
docker run --rm resume-optimizer-api:test
```

## Production and CI/CD

The Jenkins pipeline:

1. Checks out a clean revision.
2. Runs deployment-helper tests and the complete API test suite inside Docker.
3. Lints and builds the Next.js static export.
4. Builds the production API image.
5. Blocks deployment on fixable high or critical Trivy findings.
6. Verifies the build matches `origin/main`.
7. Deploys the exact commit to Render.
8. Rebuilds and deploys the web application to Firebase Hosting.

The API runs as a non-root user in a multi-stage Alpine container. Tectonic is checksum-verified and its resource bundle is warmed during the image build. Production configuration validates required secrets and rejects wildcard, localhost, or non-HTTPS CORS origins.

Deployment guides:

- [Production environment](docs/deployment/environment.md)
- [Render API](docs/deployment/render.md)
- [Firebase Hosting](docs/deployment/firebase-hosting.md)
- [Jenkins CI/CD](docs/deployment/jenkins.md)

## Design Principles

- **Evidence before keywords:** AI may improve wording and connect source-backed evidence, but it must not fabricate responsibilities, technologies, or results.
- **Master resume preservation:** tailoring creates a separate saved version; the comprehensive source remains unchanged.
- **Human approval:** generated changes are proposals that users review and control.
- **Structured editing:** projects and employment entries retain independent boundaries throughout analysis, rewriting, and rendering.
- **ATS reliability:** exports use simple, selectable text, standard section headings, real hyperlinks, controlled typography, and no decorative parsing hazards.

## Current Scope

Gemini is the active AI provider. The provider interface is ready for future adapters such as OpenAI, Claude, or Grok. PDF is the supported optimized-resume export format; the earlier DOCX export path is intentionally excluded to keep rendering predictable and ATS-friendly.
