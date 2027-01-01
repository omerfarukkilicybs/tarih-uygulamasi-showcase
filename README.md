# Tarih Uygulaması — Showcase

An interactive historical storytelling, campaign map, and gamified learning web app built with **.NET**, **PostgreSQL**, **Leaflet**, **Three.js**, **Docker**, **GitHub Actions CI/CD**, and **Microsoft Azure Container Apps**.

> **Note:** This repository is a **public showcase** (documentation and architecture overview). The full source code and content pipeline remain in a private repository.

## Live Demo

- **Web App & API:** https://tarih-api.bravestone-9c428136.polandcentral.azurecontainerapps.io

*(Hosted on Azure Container Apps with scale-to-zero; first load after idle may take 10–15 seconds.)*

---

## Highlights

- **Interactive World Map (`Leaflet 1.9.4`):** Real geographic coastlines and relief map with animated campaign routes (`Bezier` curves, moving mounted icons, flags, dust trails) and region focus/world view switching.
- **Hybrid Reading Scenes (`Three.js` + Layered Canvas):** Calm and introductory chapters use a 3D terrain scene (`Mod B`), while action/battle chapters layer dynamic atmospheric particles and slow camera motion (`Mod A`) behind transparent editorial text.
- **Audio Engine (CC0 / Public Domain + Web Audio Fallback):** Manifest-driven ambient and battle sound effects with smooth fade-in/out and mute-safe usability.
- **Gamification & Store:** Transactional coin/gold reward system (`POST /magaza/satin-al` with PostgreSQL transactions), unlockable regional skins and quotes, and seasonal filters (`Sezon 1` / `Sezon 2`).
- **Special-Day Quizzes & Progress:** One-time rewarded quizzes with explanations, badges, and yearly summary KPI counters.
- **App-Shell UI & Dual Themes:** Desktop sidebar + mobile bottom tab bar, hash routing, smooth corner page transitions, animated cards, and Light / Dark themes.

## Architecture

```mermaid
flowchart LR
    U[Mobile / Desktop Browser] --> W[Web App Shell - HTML / CSS / JS]
    W --> L[Leaflet Map + Three.js 3D Scenes]
    W --> A[ASP.NET Core API]
    A --> DB[(PostgreSQL 16)]
    GH[GitHub Actions CI/CD] --> G[GHCR Container Image]
    G --> AZ[Azure Container Apps]
    AZ --> A
```

## Tech Stack

- **Backend:** C# / ASP.NET Core Web API, PostgreSQL 16 (transactional store & quiz logic)
- **Frontend:** Vanilla HTML/CSS/JS, Leaflet 1.9.4, Three.js, Web Audio API
- **DevOps & Cloud:** Docker, GitHub Actions CI/CD, GitHub Container Registry (GHCR), Microsoft Azure Container Apps
- **Engineering Workflow:** Feature branches & Pull Requests, cache-busted static versioning, `Cache-Control: no-cache`, automated container builds

## Screenshots

*Screenshots and short demo GIFs will be added here.*

## Contact

- GitHub: [@omerfarukkilicybs](https://github.com/omerfarukkilicybs)
