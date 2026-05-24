# RadianceITS — Deployment Automation & Infrastructure

**Automated deployment pipelines and production infrastructure for teams that want to stop deploying manually.**

If your team deploys by hand, has no testing pipeline, or loses sleep over broken production releases — that's the exact problem this work is built around.

---

## What RadianceITS Does

- **CI/CD Pipeline Setup** — Automated testing and deployment on every code push. No manual steps, no human error in the release process.
- **Docker & Containerization** — Your app runs identically in development, staging, and production. Consistent environments, consistent results.
- **Staging & Production Environments** — Bad code never reaches users automatically. Approval gates, health checks, and automatic rollback on failure.
- **Multi-Service Systems** — App, database, reverse proxy, and services connected into a reliable system with proper networking and configuration.

---

## Infrastructure Systems Built

Eight production-grade systems built from scratch — each one a real operational scenario.

| Project | What It Demonstrates |
|---|---|
| **Production Waitlist API** | FastAPI + PostgreSQL + Nginx + HTTPS + Let's Encrypt + full pipeline with approval gate and SHA-based rollback |
| **Operationalizing an Existing App** | Took a real stranger's Flask repo, fixed undocumented gaps, built a complete DevOps layer from scratch |
| **Staging & Production Separation** | Two isolated EC2 environments, single image built once, per-environment secrets, manual approval gate |
| **Multi-Container System** | Flask + PostgreSQL via Docker Compose, container DNS resolution, runtime secrets, startup ordering |
| **Docker-Based CI/CD Pipeline** | Containerized Flask app, three-job pipeline, Docker Hub SHA tagging, automatic rollback on failed health check |
| **Language-Agnostic CI/CD** | Same pipeline rebuilt in Python Flask — proves concepts are not language dependent |
| **Full CD to EC2** | SSH deployment, health checks, automatic rollback — complete delivery to AWS |
| **CI Foundation** | GitHub Actions pipeline with automated tests — where it all started |

---

## The Thinking Behind the Work

Every system is built with a focus on understanding why each component exists — not just making it function. The result is infrastructure that is easier to debug, easier to hand off, and designed to handle failure gracefully.

The goal is not the most complex solution. It is the right solution for the scale and situation.

---

## Stack

`Docker` `Docker Compose` `GitHub Actions` `AWS EC2` `Nginx` `PostgreSQL` `FastAPI` `Python Flask` `Let's Encrypt` `Linux` `Bash` `Git`

---

## Get In Touch

**Website:** [radianceits.com](https://radianceits.com)
**Email:** wkvp.randunu@gmail.com
**X:** [@VimukthiRandunu](https://x.com/VimukthiRandunu)
**LinkedIn:** [Vimukthi-Randunu](https://www.linkedin.com/in/Vimukthi-Randunu)

*W.K.V.P Randunu — Kadawatha, Sri Lanka*
