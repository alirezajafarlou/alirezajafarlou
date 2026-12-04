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

## Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/LINUX-000000?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/ARCH_LINUX-000000?style=flat-square&logo=archlinux&logoColor=white" alt="Arch Linux" />
  <img src="https://img.shields.io/badge/DEBIAN-000000?style=flat-square&logo=debian&logoColor=white" alt="Debian" />
  <img src="https://img.shields.io/badge/BASH-000000?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/DOCKER-000000?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GITHUB_ACTIONS-000000?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/GIT-000000?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GITHUB-000000?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/NGINX-000000?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/CLOUDFLARE-000000?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/OPENSTACK-000000?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack" />
  <img src="https://img.shields.io/badge/POSTGRESQL-000000?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/REDIS-000000?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/SQLITE-000000?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/NODE.JS-000000?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/EXPRESS-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/JEST-000000?style=flat-square&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/JAVASCRIPT-000000?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-000000?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
</p>

---

## GitHub Stats

<div align="center">
  <p>
    <img height="185" src="https://github-readme-stats.vercel.app/api?username=alirezajafarlou&show_icons=true&bg_color=000000&title_color=ffffff&text_color=a1a1aa&icon_color=ffffff&border_color=27272a&border_radius=0" alt="Alireza Jafarlou GitHub Stats" />
    <img height="185" src="https://github-readme-stats.vercel.app/api/top-langs/?username=alirezajafarlou&layout=compact&bg_color=000000&title_color=ffffff&text_color=a1a1aa&border_color=27272a&border_radius=0" alt="Top Languages" />
  </p>
  <p>
    <img width="830" src="https://streak-stats.demolab.com?user=alirezajafarlou&background=000000&border=27272a&stroke=27272a&ring=ffffff&fire=ffffff&currStreakNum=ffffff&sideNums=ffffff&currStreakLabel=a1a1aa&sideLabels=a1a1aa&dates=71717a&border_radius=0" alt="GitHub Streak" />
  </p>
</div>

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
