<div align="center">
  <a href="https://mr-alj.is-a.dev">
    <img src="./banner.svg?v=2" alt="Alireza Jafarlou - DevOps and Cloud Infrastructure Engineer" width="100%" />
  </a>
</div>

# Alireza Jafarlou

**DevOps & Cloud Infrastructure Engineer** focused on CI/CD pipeline automation, container isolation, Linux system internals, and reliable cloud deployments.

I build practical infrastructure projects, document problems and root-cause fixes along the way, and optimize for clean, reproducible workflows.

**Command Center:** [mr-alj.is-a.dev](https://mr-alj.is-a.dev)

---

## Core Focus

- **Linux & Systems:** Arch (EndeavourOS) and Debian administration, Bash/Zsh automation, `systemd`, and LPIC-1 fundamentals
- **Containers:** Docker, multi-container Docker Compose architectures, non-root Alpine/slim builds, and image size optimization
- **CI/CD & GitOps:** GitHub Actions, automated test gates, linting, and automated container publishing to GHCR
- **Networking & Edge Security:** Nginx reverse proxies, Cloudflare DNS, TLS 1.3 (ACME), UFW firewall hardening, and SSRF defenses
- **Cloud & Infrastructure:** OpenStack IaaS, KVM virtual machines, PostgreSQL and Redis persistence, and zero-downtime deployments

---

## Featured System

### [Health API](https://github.com/alirezajafarlou/health-api) | [Live Spec](https://mr-alj.is-a.dev/health-api/)

A hardened HTTP/HTTPS service monitoring microservice and web dashboard built with Node.js, Express, and PostgreSQL.

**Technical Highlights:**

- Automated background HTTP/HTTPS health checks with configurable timeout handling and real-time status tracking
- REST API and web dashboard (monochrome light/dark themes) to register, search, edit, and delete monitored endpoints
- PostgreSQL persistence with normalized service and check history storage
- SSRF protection blocking RFC 1918 private IPv4/IPv6 ranges and DNS rebinding probes
- Production Docker image built on `node:24-bookworm-slim` excluding dev dependencies, reducing image size from **1.7 GB to 410 MB**
- Automated CI/CD pipeline via GitHub Actions running ESLint, Prettier, Jest, and Supertest before publishing images to GHCR

**Stack:** `Node.js` | `Express` | `PostgreSQL` | `Docker` | `Docker Compose` | `GitHub Actions` | `GHCR` | `Jest` | `Supertest`

---

## Learning in Public

I maintain a public engineering log documenting infrastructure setups, debugging sessions, Linux internals, and deployment notes:

- **Public Log:** [@aljdevlog](https://t.me/aljdevlog)

---

## Connect

- **Portfolio & Shell:** [mr-alj.is-a.dev](https://mr-alj.is-a.dev)
- **LinkedIn:** [linkedin.com/in/alirezajafarlou](https://linkedin.com/in/alirezajafarlou)
- **Telegram (Work):** [@alirezajafarlouwork](https://t.me/alirezajafarlouwork)
- **Telegram (Personal):** [@aljdev](https://t.me/aljdev)
- **Email:** `alirezajafarlou.work@gmail.com`

> *Building in public — one bug, fix, and deployment at a time.*
