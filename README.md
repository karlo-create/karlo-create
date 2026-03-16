# Hey, I'm Karlo 👋

Product Manager with a builder's habit. 10+ years across B2B SaaS and consulting — I ship products by day and build them by night.

Everything here is a real project I built to solve a real problem (or learn something I was curious about). Most repos are private, but here's what's inside.

---

## 🔧 What I Build With

**Frontend:** Next.js, React, TypeScript, Tailwind CSS
**Backend:** Node.js, Express, Firebase, Supabase
**AI/LLM:** Anthropic Claude API, OpenAI API, Google Generative AI, RAG pipelines
**Infrastructure:** Vercel, Firebase Auth/Firestore, Stripe
**Automation:** n8n workflows, CLI tooling
**PM & Dev:** Jira, Figma, GitHub, Agile/Scrum

---

## 📦 Projects

### resolve.hr — SME Consulting Platform
`Next.js · TypeScript · Stripe · Firebase · Tailwind`

Subscription-based platform for Croatian small business owners — packages accounting guidance, video content, manuals, and monthly consulting into a €19/month service. Full SaaS lifecycle: landing page, auth, subscription management, payment processing, and an integrated AI chatbot.

**Key technical decisions:**
- Stripe for subscription lifecycle (plans, webhooks, cancellation flows)
- Firebase Auth + Admin SDK for user management and role-based access
- Integrated AI chatbot (see below) as a core product feature, not an add-on

---

### Resolve AI Chatbot — RAG Knowledge Base Assistant
`Next.js · Anthropic Claude API · Google AI · Firebase · PDF/XLSX/DOCX parsing`

AI chatbot that answers Croatian SME accounting and administrative questions, grounded in a curated knowledge base. Built a full document processing pipeline that ingests PDFs, Word docs, and spreadsheets, chunks them (1500 char / 200 overlap), generates embeddings, and retrieves relevant context at query time.

**Architecture:**
- Server-side RAG pipeline: ingest → chunk → embed → store → retrieve → generate
- Multi-format document processing (pdf-parse, mammoth, xlsx)
- Google AI for image descriptions within documents
- Knowledge base rebuild scripts for updating the corpus without downtime
- Prompt injection defense layer

---

### AI Competitor Intelligence System
`Node.js · Anthropic API · Brave Search API · Jina AI · Express`

B2B tool that autonomously monitors competitors and generates structured intelligence reports. Built as both a CLI tool and a web service. Manages multiple client profiles, each with their own competitor landscape.

**How it works:**
- Client onboarding → AI-powered competitor identification
- Automated web research via Brave Search + Jina for content extraction
- 8-category intelligence analysis generated via Claude
- Markdown report generation, delivered via email
- Persistent client/competitor storage in JSON (CLI) with Express API layer

---

### PM Quiz Sprint — Spaced Repetition Learning App
`Next.js 15 · TypeScript · Firebase Auth · Firestore · OpenAI API · Tailwind`

Mobile-first quiz app for product management, AI PM, tech fundamentals, and UX/UI — uses spaced repetition (SM-2 algorithm) to optimize retention. Built this to prep for my own PM interviews, then turned it into a proper app.

**Key features:**
- Google sign-in → three quiz modes (Quick 5, Standard 10, Weak Spots)
- SM-2 spaced repetition with per-question scheduling
- Question deduplication via normalized hashing (no duplicates across AI-generated batches)
- Admin panel for batch question generation (OpenAI API, server-side only)
- Zod validation on all data flows

---

### n8n Competitor Intelligence Workflows
`n8n · API integrations · Automation`

Visual automation workflows for competitor monitoring — the no-code counterpart to the CLI tool above. Built to explore whether n8n could replace custom Node.js scripts for recurring intelligence tasks.

---

## 🎓 Background

- **MBA** — Algebra Bernays / Kelley School of Business (Indiana University), completing 2026
- **Published research** — Peer-reviewed paper on Agile methodology implementation in a technology startup
- **PM at NativeWaves AG** — Owned product for an enterprise streaming platform (web, mobile, smart TV), shipped into broadcaster systems serving 5M+ users
- **Led a 12-person consulting department** — 300+ projects, €200M+ in approved funding, 98% success rate

---

## 📫 Get in touch

[LinkedIn](https://linkedin.com/in/karlo-mrvic-2639a9299/) · karlomrvic@gmail.com
