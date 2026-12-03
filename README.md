# Thomas Stefen Mardianto

**Software & Data Engineer** · Jakarta, Indonesia

I build things end to end — the pipelines that move data, and the products that
sit on top of them. FastAPI and Next.js as readily as Airflow and Kafka. Most of
what I make starts as something I wanted to exist and couldn't find.

[![Portfolio](https://img.shields.io/badge/Portfolio-thomas--stefen.vercel.app-1f2328?style=flat-square)](https://thomas-stefen.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-thomasstefenm-1f2328?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thomasstefenm/)
[![LeetCode](https://img.shields.io/badge/LeetCode-t0myam-1f2328?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/t0myam/)
[![Email](https://img.shields.io/badge/Email-thomasstefenm%40gmail.com-1f2328?style=flat-square&logo=gmail&logoColor=white)](mailto:thomasstefenm@gmail.com)

---

## Now

**Data Engineer @ SG-EDTS** — GCP-based ETL pipelines across external APIs,
online sources, and raw spreadsheet reports. Airflow for orchestration, BigQuery
for the warehouse, Looker for reporting.

Two years before that at **Nolimit Indonesia**, building extraction systems and
data pipelines on Django, Scrapy, Celery and Kafka — plus the Grafana and
Prometheus monitoring to know when they broke.

Outside of work I build products: full-stack apps, developer tooling, and the
occasional thing that exists purely because it annoyed me that it didn't.

---

## What I work with

| | |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · Go · Rust · Scala · SQL |
| **Product** | Next.js · React · React Native / Expo · Tailwind · shadcn/ui · Convex |
| **Backend** | FastAPI · Django · Node.js · Express · PostgreSQL |
| **Data** | Airflow · BigQuery · Kafka · Celery · Looker |
| **Acquisition** | Scrapy · Scrapyd · Playwright · Selenium |
| **Infra** | Docker · Kubernetes · GCP · Grafana · Prometheus |

---

## Selected work

### Products & tooling

**[Command Kestrel](https://github.com/T0MYAMMM/command-kestrel)** — A calm
local dashboard for one machine — Windows, WSL2, Linux or macOS. Storage,
memory, processes and battery at a glance, cleanup that only runs after you
approve it, and a read-only MCP server so AI agents can check the machine
before a big build or download. Rust.

**[PUSAKA](https://github.com/T0MYAMMM/pusaka-app)** — End-to-end encrypted
vault for passwords, secure notes and documents. FastAPI + SQLAlchemy behind a
REST API, Next.js 16 frontend with shadcn/ui and TanStack Query, httpOnly
cookie auth. Fully decoupled — the frontend never server-renders your data.

**[Inharmonia](https://github.com/T0MYAMMM/inharmonia)** — A calm practice room
for piano harmony: chords, voicings, progressions, comping and fills.
React + Vite.

**[DocGen](https://github.com/T0MYAMMM/docs-generator-app)** — Documentation
generator for TypeScript, JavaScript and Python. Static analysis owns everything
factual — signatures, types, docstrings, decorators — and an optional local LLM
writes prose only for symbols that lack it. Runs entirely on your machine, no
API keys.

**[distributed-server-monitoring-dashboard](https://github.com/T0MYAMMM/distributed-server-monitoring-dashboard)**
— Real-time monitoring for distributed servers: CPU, memory, disk, network,
uptime and Tailscale identity per machine. Go backend, Next.js frontend.

**[log-geulis](https://github.com/T0MYAMMM/log-geulis)** — A language-agnostic
standard log format plus the tooling around it. *Geulis* is Sundanese for
beautiful, because logs deserve to be.

**[nille-app](https://github.com/T0MYAMMM/nille-app)** — *The Ocean in Your
Pocket.* Cross-platform app for ornamental fish hobbyists — species
identification, aquarium tracking, maintenance reminders. React Native + Expo.

**In private repos** — *Ikimasho*, a travel planner and journal (Next.js web +
Expo mobile) with an MCP server so an AI agent can plan a trip with you;
*Doeedd*, a budgeting app (NestJS API, React PWA, shared Zod contracts) with a
Python finance agent; *CertAcademy*, local study apps for 59 cloud, data and AI
certifications across 8 academies; *Merlin Times*, a private daily digital
newspaper put together by a scheduled agent.

### Data acquisition

Collecting data at scale is the thread running through most of my work —
government registries, academic archives, marketplaces, news and social
platforms. A representative slice:

**[crawler-docker](https://github.com/T0MYAMMM/crawler-docker)** — Distributed
scraping system on Dockerized Scrapyd with Kubernetes orchestration, processing
5,400 phrases hourly across multiple search engines.

**[kemenkes-apotek-rs-selenium-scraper](https://github.com/T0MYAMMM/kemenkes-apotek-rs-selenium-scraper)**
— Selenium scraper collecting Indonesia's publicly listed pharmacies and
hospitals — names, locations and addresses — reconciled from two sources and
exported for analysis.

**[tlusr-scraper-playground](https://github.com/T0MYAMMM/tlusr-scraper-playground)**
— Next.js dashboard over a `Crawler → Scraper → Parser` pipeline: live queue
monitoring and a browser for the structured articles the parser emits.

### Data & tooling

**[data-transformer](https://github.com/T0MYAMMM/data-transformer)** — A
browser-based transformation tool for data work: load CSV, TSV, Excel or JSON
with format auto-detection, run Python transforms over it, and diff or merge
two datasets side by side.

**[idn-stock-forecasting-mlops](https://github.com/T0MYAMMM/idn-stock-forecasting-mlops)**
— End-to-end MLOps pipeline forecasting BBCA stock: automated collection via
yfinance, feature engineering, hyperparameter tuning, MLflow model registry.

---

## Currently exploring

**[Cadence](https://github.com/T0MYAMMM/social-media-content-management)** — a
social content OS for Instagram and Threads that runs the whole rhythm from
spark to published: an idea board, a studio for single posts and multi-slide
stories, a drag-and-drop pipeline, a calendar, analytics and one inbox for
comments, mentions and DMs. At its centre is a brand profile (voice, pillars,
audience, goals) and an AI copilot grounded in it and in your past content,
using vector search over Convex and Claude. Next.js 16, React 19, Convex,
Tailwind 4.

---

## Background

**B.Eng, Information System & Technology** — Institut Teknologi Bandung, 2020–2024

Previously an IT Associate Consultant Intern at Altha Consulting, working on ERP
system audits and national data center assessment.

---

<sub>A good share of my work lives in private repositories — what's public here is
a slice, not the whole picture. Happy to talk through the rest.</sub>
