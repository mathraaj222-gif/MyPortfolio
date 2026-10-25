<div align="center">

# MathRaaj Portfolio

**A portfolio that answers questions and builds its interface around them.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?logo=amazonaws&logoColor=white)

[Live Portfolio](#)

<!-- Place a walkthrough GIF or preview in docs/hero.gif -->
<!-- <img src="docs/hero.gif" alt="AI Guide generating an interface from a visitor's question" width="80%"> -->

</div>

---

> This repository documents how I think and build. It is a reference, not a template.

## Overview

Visitors ask a question and the site responds with a grounded, cited answer **and** an interface designed specifically for that kind of question. This is powered by an interactive AI Guide using retrieval-augmented generation (RAG) over authentic portfolio data and ingested technical documents.

## GenUI

The AI Guide detects visitor intent and selects the matching interface archetype. The AI provides structured narrative context and layout directives, while each component is handcrafted for design consistency, accessibility, and zero layout shift.

| Visitor asks about | Interface archetype | What gets rendered |
|---|---|---|
| **Specific project or architecture** | `project_showcase` | Interactive project card with problem narrative, stack badges, and source links |
| **Commercial work & role impact** | `experience_highlight` | Commercial timeline, engineering responsibilities, and leadership insight |
| **Certifications & credentials** | `credential_card` | Verified accreditation details, issuing authority, and credential ID |
| **Full-stack capabilities / systems** | `modular_systems` | Multi-pillar architectural breakdown of connected engineering components |
| **Domains outside portfolio scope** | `gap_analysis` | Transparent evaluation acknowledging the gap with transferable core skills |

## Building With AI

I used modern AI tools to accelerate development—iterating on prompt design, generating boilerplate, and refining interactive UI components. Crucial architectural and product decisions remained human-led:

- **Enforced JSON Schemas:** Designed strict system prompts to guarantee reproducible, structured responses from Groq and OpenAI without hallucinated formatting.
- **Predefined UI over Runtime Generation:** Chose deterministic, hand-crafted React layouts over runtime-generated code for predictable styling, rock-solid security, and instant loading.
- **Microservice Decoupling:** Isolated Python's vector search and RAG engine from the Node.js REST API to keep dependency footprints minimal and services independently scalable.

## Architecture

The repository is organized as a monorepo containing four main services and automated GitHub Actions deployment pipelines:

```
                                  ┌────────────────────────┐
                                  │   Public Portfolio     │
                                  │ (React + Vite :3000)   │
                                  └──────────┬─────────────┘
                                             │
                       ┌─────────────────────┴─────────────────────┐
                       │                                           │
                       ▼                                           ▼
         ┌───────────────────────────┐               ┌───────────────────────────┐
         │     Backend REST API      │               │     AI Engine (RAG)       │
         │ (Node + Express + TS :5000)│               │  (FastAPI + Python :8000) │
         └─────────────┬─────────────┘               └─────────────┬─────────────┘
                       │                                           │
                       ├─────────────────────┐                     │
                       ▼                     ▼                     ▼
              ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
              │  Supabase (PG)  │   │  Prisma Client  │   │ ChromaDB Vector │
              │   PostgreSQL    │   │      ORM        │   │ + FastEmbed/LLM │
              └─────────────────┘   └─────────────────┘   └─────────────────┘
                       ▲
                       │
         ┌─────────────┴─────────────┐
         │      Admin Dashboard      │
         │  (React + Vite + JWT :3001)│
         └───────────────────────────┘
```

| Service | Stack | Description |
|---|---|---|
| `frontend/` | React 18, Vite | Public portfolio with AI Guide Canvas & GenUI showcase |
| `admin/` | React 18, Vite, React Router | CMS dashboard for managing portfolio entries with JWT auth |
| `backend/` | Node.js, Express, TypeScript, Prisma, Supabase | REST API with Gzip compression, rate limiting, and caching |
| `ai-backend/` | Python, FastAPI, ChromaDB, FastEmbed, Groq / OpenAI | Hybrid RAG retrieval, document chunking, and AI Guide |

**Infrastructure:** Docker, AWS Elastic Beanstalk (Backend), AWS Amplify (Frontends), Amazon CloudFront, Amazon S3, GitHub Actions CI/CD.

## Key Decisions

- **RAG over fine-tuning:** Answers stay grounded in authentic documents and update immediately upon file upload without costly retraining.
- **Separate Python AI service:** Keeps machine learning and vector search dependencies independent from the core Node API.
- **Predefined UI:** Delivers polished, accessible, and predictable components instead of raw, uncontrolled generative code.
- **Aggregated `/portfolio` endpoint:** Bundles all sections in a single database roundtrip with HTTP cache headers (`s-maxage=300`).

## Running Locally

Each service has a `.env.example`. You will need a Supabase project and a Groq or OpenAI API key.

```bash
# 1. Backend REST API (Port 5000)
cd backend && npm install && npx prisma migrate dev && npm run dev

# 2. AI Engine (Port 8000)
cd ai-backend && python -m venv venv && .\venv\Scripts\activate && pip install -r requirements.txt && uvicorn app.main:app --reload --port 8000

# 3. Public Portfolio (Port 3000)
cd frontend && npm install && npm run dev

# 4. Admin Dashboard (Port 3001)
cd admin && npm install && npm run dev
```

## Contact

**MathRaaj** · [GitHub](https://github.com/mathraaj222-gif) · [LinkedIn](https://linkedin.com) · [Email](mailto:contact@mathraaj.dev)

## License

[MIT](LICENSE)