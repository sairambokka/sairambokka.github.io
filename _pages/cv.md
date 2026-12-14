---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Sairam Bokka
======
* sairambokka23@gmail.com
* [github.com/sairambokka](https://github.com/sairambokka)
* [linkedin.com/in/bokka-sairam](https://www.linkedin.com/in/bokka-sairam)
* [sairambokka.github.io](https://sairambokka.github.io/)
* Authorized to work in the US on F-1 STEM OPT through May 2028; will need H-1B sponsorship later.
* Open to relocating anywhere in the US

Education
======
* **M.S. Cybersecurity**, UMBC, May 2025
  * GPA: 4.0/4.0

* **B.Tech. Electronics & Communications Engineering**, Guru Nanak Institutions Technical Campus, August 2022
  * GPA: 3.6/4.0

Work Experience
======
* **Full Stack Software Developer**, Corca Research Inc (browser-based technical computing editor), Remote (Jan 2026 – Present)
  * Owned Hints, a Python auto-evaluation library for math answers, from its start; widened how it is triggered from a single equal sign to text selection plus an automatically appearing "shadow" equal sign, work that led to the full-time offer.
  * Built an app-wide UI overhaul, translating Figma designs into reusable React components and delivering the direct messages interface.
  * Built the team-wide "verify" Claude skill, which reproduces bugs by checking the code, what the app actually renders, and the network logs. Work AI-assisted day to day with Claude Code, Cursor, Greptile for code review, and the Linear agent in Slack for issue intake.
  * Shipped a Notion-style slash-command menu (12 block types) behind 34 unit and integration tests; every PR is gated in GitHub Actions on Jest, Storybook tests, type checks, and lint, with funnels tracked in PostHog.
  * Delivered 8+ interactive chart types (histogram, boxplot, scatter, FFT, polynomial fit) plus descriptive statistics with zero user data leaving the browser, by building a data-analysis subsystem in TypeScript and Python (NumPy, Plotly) on Pyodide/WebAssembly.
  * Extended tab-to-autocomplete hints across 10+ domains by owning the hint engine end to end (context resolver, ranking logic, unit carry-through); added 15+ transpiler function classes (10 statistical measures) and unit support across 8 PRs.
  * Merged 65+ pull requests (~20K lines across 450+ files) spanning the frontend, the in-browser compute layer, and CI, all built test-first.

* **Software Engineering Intern**, RootsID LLC (Feb 2025 – May 2025)
  * Cut development time by 30% and removed 200+ lines of duplicated logic by refactoring a JavaScript/TypeScript pilot codebase into 5+ reusable Node.js packages.
  * Cut environment setup time by 25% with Docker Compose workflows for 4+ microservices on Linux, and resolved 15+ critical bugs behind 30% of runtime crashes.
  * Enabled 100+ users to sign documents in-browser with no desktop client, via REST APIs and KERI-based identity credentials.

* **Security Engineering Intern**, Tenable Network Security, Columbia, MD (June 2024 – August 2024)
  * Cut lookup turnaround from 3 to 5 days to under 24 hours (80% faster) via a Python Slack bot running async REST lookups across 8 repos.
  * Implemented role-based access control, secret rotation and least-privilege IAM policies for production systems, supporting SOC 2 compliance and secure authentication workflows.
  * Reached 95% test coverage before handoff to the platform team by writing 50+ Python unit tests and containerizing the bot with Docker.
  * Cut manual release effort by 40% with a Jenkins CI/CD pipeline wired to Git for automated builds, tests, and deploys; tracked all work in Jira.

* **Software Engineer**, Concentrix Catalyst, Hyderabad, IN (March 2022 – June 2023)
  * Shipped 5,000+ lines across 4 applications for the ICICI Bank digital platform, building full-stack features on a Java Spring Boot backend with a React frontend and contributing to core architecture from design and code review through release.
  * Tuned the slow queries that surfaced under banking traffic volumes across 3 databases (PostgreSQL, Oracle SQL, MySQL), and wrote the RESTful API endpoints and data layer behind them, including schema design and multi-table joins.
  * Kept service access least-privilege across 3 AWS services by managing IAM users, roles, and policies, EC2 instances for the application environments, and S3 buckets for static and document assets.
  * Built modular Adobe Experience Manager templates that let 8+ non-technical authors launch high-traffic pages on their own.

Skills
======
* **Frontend & UI**
  * React, TypeScript, Next.js, Figma-to-component implementation, reusable React components, Tailwind CSS, HTML5, CSS, WebAssembly (Pyodide)

* **Languages**
  * TypeScript, JavaScript, Python, Java, SQL

* **Backend**
  * Node.js, Express.js, Ruby on Rails, Java Spring Boot, FastAPI, RESTful APIs, Microservices, WebSocket, Socket.IO

* **Databases**
  * PostgreSQL, MySQL, Oracle SQL, Supabase, schema design, query optimization

* **Cloud & DevOps**
  * AWS (EC2, S3, IAM), Docker, Docker Compose, GitHub Actions, Jenkins, CI/CD, Git, Linux

* **Testing & Tooling**
  * Storybook, Jest, Playwright, PostHog, Claude Code, Cursor, Greptile, Linear, Jira

* **AI & LLM Tooling**
  * Claude API, LangChain, CrewAI, MCP, PyTorch, multi-agent systems, LLM integration, prompt design and evaluation, custom Claude skills

* **Certifications**
  * CompTIA Security+

Projects
======
  <ul>{% for post in site.portfolio reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
