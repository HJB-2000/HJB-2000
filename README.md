# Jassim Bahmida

**Software Engineering Student · 1337 (42 Network), Khouribga · Backend & Systems · C/C++ · Python · TypeScript/Go**

I'm a software engineering student at **1337 (42 Network)** in Khouribga, Morocco. I completed the **Common Core at 100% (level 12.15/21)** and am currently in the **42 Advanced Part**. I build **real-time backend services** (NestJS, Go, PostgreSQL, Kafka, Redis) and **low-level systems tools** (C/C++ HTTP servers, Unix shell, reverse-engineering tooling). I'm a merged contributor to **rizin** and **radare2**, and I practice security research on **Hack The Box** and real-scope bug-bounty programs.

**Seeking a 4–6-month PFE internship — available immediately — for Backend, Full-Stack, Systems, or Reverse Engineering / Security roles. On-site in Morocco or remote (UTC+1). Open to contract work.**

[![Email](https://img.shields.io/badge/Email-jassim123bahmida%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jassim123bahmida@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jassim%20Bahmida-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jassim-bahmida-218a60248/)
[![Hack The Box](https://img.shields.io/badge/Hack%20The%20Box-loki963%20%C2%B7%20Level%2017-111111?style=flat-square)](https://profile.hackthebox.com/profile/01a03ac6-c644-706d-a703-5a24693c763d)

---

## Open Source

- **[rizin #6079](https://github.com/rizinorg/rizin/pull/6079) — merged March 2026**  
  Fixed issue #2205 so disassembly operands resolve to preferred, meaningful symbols when flags share an offset. Added a preferred-flag API, an operand resolver, and unit tests **(+202 LOC across 5 files)**.

- **[radare2 #24557](https://github.com/radareorg/radare2/pull/24557) — merged September 2025**  
  Fixed a NULL-pointer crash in the visual-panel path (`__set_read_only`, `libr/core/panels.c`), triggered by running `v` with `bin.relocs.apply=true`.

---

## Featured Projects

### [NexusCampus](https://github.com/NexusCampus/nexusCampusV-1) — Tech Lead, team of 4 · ft_transcendence (2026)
A real-time student workspace: notes, AI study copilot, scheduling, group/private chat, collectives and friends.

- **My scope:** led the 4-person team and owned the **chat service, Kafka event flow, WebSocket gateway, collectives and friends**.
- **Backend:** NestJS/TypeScript + Go services; PostgreSQL with one schema and restricted role per service, pooled through **PgBouncer**; **Redis** for caching and online status; **Kafka** for chat events; **WebSocket gateway** for live messaging and presence; **NGINX** HTTPS gateway; **Docker Compose**.
- **Frontend:** React, TypeScript, Vite, Tailwind CSS.

### [Webserv](https://github.com/HJB-2000/webserer_core) — HTTP/1.1 server in C++98 (Jul 2026)
Built from scratch with an **epoll** event loop, keep-alive connections, chunked transfer, virtual hosting, **CGI execution**, autoindex, and a configuration parser.  
**7.3k LOC across 50 files.**

### [Minishell](https://github.com/HJB-2000/42_minishell) — Unix shell in C (Jul 2025)
A Bash-like shell with a **lexer/parser and AST**, variable and glob expansion, pipelines, redirections/heredocs, signal handling, built-ins, and a custom allocator.  
**11.8k LOC across 166 files.**

### [Inception](https://github.com/HJB-2000/inception) — Dockerized WordPress stack (Aug 2026)
A **9-service Docker Compose stack**: NGINX/TLS, PHP-FPM, MariaDB, Redis, FTP, static site, Adminer, cAdvisor, and Uptime Kuma — with a private network, persistent volumes, Docker secrets, and healthchecks.

---

## What I Work On

### Backend & Full-Stack
- **Languages:** TypeScript, Go, Python, SQL — plus C/C++ when close to the machine
- **Backend:** NestJS, REST, WebSockets, Kafka, Redis, Prisma, PgBouncer
- **Data:** PostgreSQL (schemas, roles, pooling), Redis; database design for multi-service apps
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, HTML, CSS
- **Ops:** Docker, Docker Compose, NGINX (HTTPS/TLS), Linux, Git, Make

### Systems & Low-Level
- **Languages:** C, C++
- **Concepts:** processes, threads, mutexes/semaphores, signals, pipes, sockets, epoll/I/O multiplexing, TCP/IP, HTTP/1.1, CGI, memory management, Makefiles
- **Debugging:** GDB, Valgrind-style debugging workflows, static/dynamic analysis

### Reverse Engineering & Security
- **Tools:** radare2, rizin, IDA, GDB; Python scripting for tooling (in progress)
- **Topics:** static and dynamic binary analysis, ELF binaries, x86-64 disassembly, CTF/pwn practice, vulnerability triage and report writing
- **Open source:** 2 merged upstream fixes in rizin/radare2 (above)
- **Hack The Box:** **Level 17** — [`loki963`](https://profile.hackthebox.com/profile/01a03ac6-c644-706d-a703-5a24693c763d)
- **Bug bounty practice:** submitted reproducible reports on **HackerOne** and **Intigriti** programs (several closed as **duplicates** — real-scope recon, impact assessment and report-writing practice). No false claims of bounties or severity; I update this when a report is accepted or disclosed.
- **Responsible disclosure:** I publish write-ups only for retired/authorized targets; no active-machine spoilers.

### Spoken Languages
- **Arabic** — native · **English** — professional working proficiency (language of study and work) · **French** — intermediate

---

## More 42 Common Core Work

I completed the full Common Core (100%) and passed **42 Exam Ranks 02–06** — written C exams held under exam conditions.

| Project | What it covers |
|---|---|
| **Libft** | Re-implementation of the C standard library and utility functions (linked lists, memory, strings) |
| **ft_printf** | Variadic functions and formatted output, re-implementing `printf` |
| **get_next_line** | Line-by-line file/stream reading with buffered static storage |
| **[push_swap](https://github.com/HJB-2000/push-swap)** | Sorting on two stacks with a minimal operation count (ranking, algorithm selection) |
| **fract-ol** | 2D graphics, fractal rendering and event-driven programming with MiniLibX |
| **minitalk** | Client/server data exchange using UNIX signals (`SIGUSR1`/`SIGUSR2`) |
| **[Philosophers](https://github.com/HJB-2000/42_Philosophers)** | Dining philosophers: threads + mutexes (mandatory) and processes + semaphores (bonus) |
| **[miniRT](https://github.com/HJB-2000/mini_raytracer)** | Ray tracer in C: scene parsing, intersections, lighting, shadows; rendered with MLX42 |
| **Born2beroot** | Linux system administration and virtualization: users, permissions, services, security |
| **NetPractice** | TCP/IP addressing, subnet masks, gateways, routing and OSI layers |
| **C++ Modules 00–09** | OOP: classes, inheritance, polymorphism, templates, STL containers, exceptions, casts |
| **[Inception](https://github.com/HJB-2000/inception)** | Docker Compose multi-service infrastructure |
| **[Webserv](https://github.com/HJB-2000/webserer_core)** | HTTP/1.1 server in C++98 (epoll, CGI, config parser) |
| **[Minishell](https://github.com/HJB-2000/42_minishell)** | Bash-like shell in C |
| **[ft_transcendence / NexusCampus](https://github.com/NexusCampus/nexusCampusV-1)** | Full-stack real-time web platform (Tech Lead, team of 4) |
| **ft_resume** | Peer-interview and resume/communication exercise |

---

## Tech Stack

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Reverse engineering & debugging:** radare2 · rizin · GDB · IDA · static and dynamic binary analysis

---

## Currently

- Contributing to **rizin** and **radare2** (C) — more upstream fixes, tests and reviews in progress.
- Building **Python automation / backend tooling** (work in progress; repos will be linked when ready).
- Practising on **Hack The Box** (Level 17, `loki963`) and submitting reports on **HackerOne / Intigriti** programs.
- Looking for a **4–6-month PFE internship** (available immediately) in **backend, full-stack, systems, or reverse engineering / security** — Morocco on-site or remote (UTC+1).
- Open to **contract / freelance** work: NestJS/Go backend features, C/C++ debugging, automation scripts.

---

## Contact

- **Email:** [jassim123bahmida@gmail.com](mailto:jassim123bahmida@gmail.com)
- **LinkedIn:** [linkedin.com/in/jassim-bahmida-218a60248](https://www.linkedin.com/in/jassim-bahmida-218a60248/)
- **Hack The Box:** [loki963 — Level 17](https://profile.hackthebox.com/profile/01a03ac6-c644-706d-a703-5a24693c763d)
- **Location:** Khouribga, Morocco (UTC+1)
