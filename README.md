# Jassim Bahmida

Security-focused 1337 (42 Network) student specializing in low-level systems, reverse engineering, and exploit development.

## About

I work at the intersection of systems programming and offensive security, with hands-on experience analyzing binaries and debugging complex low-level behavior. My practical toolset includes radare2, GDB, and IDA, and I primarily build in C, C++, and Python.

## 🛠 Prior Contributions

---

### [radare2 PR #24557: Fix null-pointer dereference in ELF parser](https://github.com/radareorg/radare2/pull/24557)
THIS PR improved parser robustness and prevented segmentation faults when handling malformed ELF binaries.

### [rizin PR #6079: Fix issues #2205 {Resolve aav.aav operand symbols to preferred non-auto flags}](https://github.com/rizinorg/rizin/pull/6079) 
THIS PR fixes issue #2205 where disassembly operand rendering can show auto-generated `aav.aav.0x...` names instead of meaningful symbols when multiple flags exist at the same offset.

---
## Currently Working On

- Building a customizable web server from scratch in C++  
	Designing core HTTP handling, connection management, and modular configuration to strengthen systems and network programming skills.

## Projects

### Systems and Low-Level Engineering
- [web-server: {nginx like} from scratch](https://github.com/HJB-2000/webserer_core)
  Web Server Core: C++ HTTP server built from scratch, NGINX-style architecture — request parsing, CGI handling, connection management via advanced I/O multiplexing, modular config.
- [inception: docker project](https://github.com/HJB-2000/inception)
		This repository contains a Docker-based web platform built as part of the 42 school project, "Inception". The stack runs several services in isolated containers and exposes a production-like architecture for a WordPress site behind NGINX with TLS.
	The current build intentionally includes the following services:
	MariaDB
	WordPress + PHP-FPM
	NGINX with TLS
	Redis
	FTP
	Static site
	Adminer
	cAdvisor
	Uptime Kuma

- [push-swap](https://github.com/HJB-2000/push-swap)  
	Algorithm-focused C project emphasizing operation minimization and performance.
- [42_minishell](https://github.com/HJB-2000/42_minishell)  
	Custom Unix shell with command parsing, process control, and core Bash-like behavior.
- [mini_raytracer](https://github.com/HJB-2000/mini_raytracer)  
	C-based ray tracer demonstrating 3D math, rendering fundamentals, and optimization.
- [1337-CPP-Piscine-Systems-Deep-Dive](https://github.com/HJB-2000/1337-CPP-Piscine-Systems-Deep-Dive)  
	Advanced C++ exercises centered on systems-level design and implementation.

### Security and Reverse Engineering
- [IDA experiments](https://github.com/HJB-2000/IDA)  
	Reverse engineering and patching exercises using IDA workflows.
- [radare2 contribution](https://github.com/radareorg/radare2/pull/24557)  
	Upstream bug fix in radare2 ELF parsing logic (PR #24557).

### Web Development
- [artist_portfolio](https://github.com/HJB-2000/artist_portfolio)  
	Full-stack portfolio application built with Next.js and modern JavaScript tooling.

## Core Skills

- Reverse Engineering: radare2, GDB, IDA
- Binary Security: exploitation basics, vulnerability analysis, pwn practice
- Programming: C, C++, Python, JavaScript
- Systems and Tooling: Linux, Git, debugging, scripting

## Contact

- GitHub: [HJB-2000](https://github.com/HJB-2000)
- LinkedIn: [jassim-bahmida](https://www.linkedin.com/in/jassim-bahmida-218a60248)
- Email: jassim123bahmida@gmail.com
