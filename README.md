<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/header-static.svg">
  <img src="assets/header.svg" width="100%" alt="Abhishek Prajapati — computer science undergraduate building full-stack applications and exploring AI and geospatial systems">
</picture>

I’m **Abhishek**, a computer science undergraduate building backend services, full-stack applications and tools for exploring data. I like working across the API, data model and interface—and understanding what happens when a system fails.

[Projects](#featured-projects) · [Languages & tools](#languages--tools) · [Open source](#open-source-contributions) · [Current focus](#research--current-focus) · [Connect](#connect) · [Static header](assets/header-static.svg)

## Languages & tools

Technologies used in my projects, grouped by the work they support.

**Languages**

<p><img src="assets/icons/java.svg" width="44" height="44" alt="Java"> <img src="assets/icons/python.svg" width="44" height="44" alt="Python"> <img src="assets/icons/javascript.svg" width="44" height="44" alt="JavaScript"> <img src="assets/icons/typescript.svg" width="44" height="44" alt="TypeScript"> <img src="assets/icons/html.svg" width="44" height="44" alt="HTML"> <img src="assets/icons/css.svg" width="44" height="44" alt="CSS"></p>

**Backend & data**

<p><img src="assets/icons/spring.svg" width="44" height="44" alt="Spring Boot"> <img src="assets/icons/maven.svg" width="44" height="44" alt="Maven"> <img src="assets/icons/fastapi.svg" width="44" height="44" alt="FastAPI"> <img src="assets/icons/postgresql.svg" width="44" height="44" alt="PostgreSQL and SQL"></p>

**Frontend**

<p><img src="assets/icons/react.svg" width="44" height="44" alt="React"> <img src="assets/icons/nextjs.svg" width="44" height="44" alt="Next.js"> <img src="assets/icons/tailwind.svg" width="44" height="44" alt="Tailwind CSS"></p>

**Delivery & research**

<p><img src="assets/icons/docker.svg" width="44" height="44" alt="Docker"> <img src="assets/icons/git.svg" width="44" height="44" alt="Git"> <img src="assets/icons/github.svg" width="44" height="44" alt="GitHub"> <img src="assets/icons/githubactions.svg" width="44" height="44" alt="GitHub Actions"> <img src="assets/icons/numpy.svg" width="44" height="44" alt="NumPy"> <img src="assets/icons/scikitlearn.svg" width="44" height="44" alt="scikit-learn"></p>

I use JUnit, Vitest, Playwright and pytest for verification, and Render for hosted previews. My scientific Python work is experimental; I do not treat a prototype score as a validated real-world prediction.

## Featured projects

### Custerra

<a href="https://github.com/Ap-95671/custerra#v3-product-previews"><img src="assets/projects/custerra.svg" width="100%" alt="Custerra — understand hazards, navigate uncertainty"></a>

<img src="assets/projects/custerra-logo.jpg" width="56" height="56" alt="Custerra project logo">

A geospatial natural-hazard workspace for exploring source-linked evidence, planning routes, and monitoring saved journeys. V3 adds map-linked earthquake history, destination comparison, regional road closure reports, and account-aware offline journey copies.

**Java · Spring Boot · PostgreSQL · Next.js · TypeScript · Leaflet**

V3 is in draft review. The hosted preview runs V2.

[Source repository](https://github.com/Ap-95671/custerra) · [V3 pull request](https://github.com/Ap-95671/custerra/pull/19) · [V3 screenshot gallery](https://github.com/Ap-95671/custerra#v3-product-previews) · [V2 staging preview](https://custerra-v2-staging.onrender.com) · [Project board](https://github.com/users/Ap-95671/projects/3)

![Custerra V3 map showing USGS earthquake observations and a source evidence panel near San Francisco](assets/projects/custerra-v3-explorer.jpg)

Captured from the local V3 candidate using public San Francisco coordinates. Earthquake evidence: [USGS](https://earthquake.usgs.gov/fdsnws/event/1/). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

### AbhiAI

<a href="https://github.com/Ap-95671/abhiai-backend"><img src="assets/projects/abhiai.svg" width="100%" alt="AbhiAI — assistant and social software built across the stack"></a>

An AI assistant and social application with a Java backend and a Next.js web client. I’m working on provider routing, streaming conversations, persistence and clear client/server boundaries.

**Java · Spring Boot · PostgreSQL · Next.js · React · TypeScript**

**State:** active development. Provider availability and product reliability are ongoing engineering work.

[Backend](https://github.com/Ap-95671/abhiai-backend) · [Web client](https://github.com/Ap-95671/abhiai-frontend) · [Development roadmap](https://github.com/users/Ap-95671/projects/2) · [Screenshot gallery](https://github.com/Ap-95671/abhiai-frontend#product-screenshots)

![AbhiAI conversation workspace with model selection and an open assistant panel](assets/projects/abhiai-assistant-workspace.png)

<details>
<summary>See the AbhiAI social feed</summary>

![AbhiAI social workspace showing post composition, visibility controls, and sample content](assets/projects/abhiai-social-feed.png)

</details>

These screenshots use a test account and sample content.

### Quantum Atom Lab (Atomic Model)

<a href="https://quantum-atom-lab-ap95671.pages.dev/"><img src="assets/projects/atomic.svg" width="100%" alt="Quantum Atom Lab draws atomic orbitals and supports interactive experiments"></a>

An interactive computational science workspace for exploring all 118 elements, comparing 3D orbitals, and running experiments in molecular bonding, spectroscopy, and quantum dynamics.

**Python · TypeScript · Three.js · WebGL**

The public lab runs directly in the browser on Cloudflare Pages. The Live Atom development preview adds complete reference electron configurations, occupancy-weighted density, shell isolation, and separate Live Atom and Static Orbitals workspaces. The full local Python edition supports advanced Hartree–Fock and density functional theory calculations.

The Live Atom candidate passed scientific and browser CI and is in draft review. [Validation run](https://github.com/Ap-95671/atomic-model/actions/runs/46601925700)

[Live lab](https://quantum-atom-lab-ap95671.pages.dev/) · [Source repository](https://github.com/Ap-95671/atomic-model) · [Live Atom development preview](https://github.com/Ap-95671/atomic-model/pull/12) · [Project board](https://github.com/users/Ap-95671/projects/4)

[![Live Atom development preview showing the occupied subshells and combined electron density of neutral iron](https://raw.githubusercontent.com/Ap-95671/atomic-model/3b8f75a97ab776634b4e49f554235d300a128194/docs/screenshots/preview-live-atom.jpg)](https://github.com/Ap-95671/atomic-model/pull/12)

Captured from the Live Atom development preview. The displayed density uses a screened independent-orbital model.

## Open-source contributions

- [Spring Batch #5679](https://github.com/spring-projects/spring-batch/pull/5679) fixes late binding for scoped beans in child application contexts. The maintainer rebased the fix and regression test onto `main`. [Upstream commit](https://github.com/spring-projects/spring-batch/commit/d8035ddbcdc8d83e87d9e36021aa4430f3ae42b5)
- [Apache Arrow Java #1507](https://github.com/apache/arrow-java/pull/1507) adds support for `DriverManager` login deadlines in Flight SQL JDBC and cleans up abandoned connections. [Merged commit](https://github.com/apache/arrow-java/commit/758fb56b8e62707551881efc9441e9e9a882088d)
- [Apache Fineract #6980](https://github.com/apache/fineract/pull/6980) fixes warnings in the generated Feign and Retrofit clients and adds a Feign query encoding regression test. [Merged contribution commit](https://github.com/apache/fineract/commit/40a55b1ecf645d2bf512b5f258a5b930cc79fbeb)

## Research

- **[Persistent Memory Architectures for LLMs](https://github.com/Ap-95671/llm-persistent-memory)** — Research in progress on privacy-aware memory adjudication, retrieval and reproducible evaluation. Includes a preserved synthetic experiment and an experimental policy prototype; public-benchmark evaluation is pending.
- **Adaptive Secure Memory Controller** — Research in progress with a Python prototype. The repository remains private pending co-author and institutional disclosure approval.

## Research & current focus

I’m interested in **software architecture, AI applications, geospatial computing and system reliability**. I’m developing these interests through project work and study.

- **Building:** Custerra’s release readiness and AbhiAI’s assistant/social workflows.
- **Exploring:** reproducible evaluation, geographic/time holdouts and honest uncertainty.
- **Improving:** API contracts, failure behavior, tests and technical documentation.

My environmental-classification experiments remain research-only. No publication, accepted paper or granted patent is claimed here.

## GitHub activity

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/activity/calendar-static.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity/contribution-snake-dark.svg">
  <img src="assets/activity/contribution-snake-light.svg" width="100%" alt="Animated snake traversing Abhishek’s actual GitHub contribution calendar; a static calendar is linked below">
</picture>

[Static calendar](assets/activity/calendar-static.svg) · [GitHub activity](https://github.com/Ap-95671?tab=overview) · [Refresh workflow](https://github.com/Ap-95671/Ap-95671/actions/workflows/contribution-visuals.yml)

Updated weekly from GitHub’s contribution calendar. The static snapshot records the generated date and reported count.

The portfolio focuses on the systems above. Contribution counts describe GitHub activity, rather than proficiency or a ranking.

## Connect

<a href="https://github.com/Ap-95671"><img src="assets/icons/github.svg" width="28" height="28" alt="GitHub"></a> [GitHub](https://github.com/Ap-95671) · [LinkedIn](https://www.linkedin.com/in/abhishek-prajapati-a05252254/)

<sub>Custom local SVG artwork; no remote statistics-card service. Technology marks belong to their owners. [Asset credits and animation maintenance](ASSETS.md).</sub>
