# Hi, I'm Johnmark Enriquez 👋

### Senior Full-Stack Software Engineer | AI Agents · MCP · Temporal Graph RAG · Laravel · React · TypeScript

I'm a senior full-stack engineer with **8+ years of web development experience** across healthcare platforms, business systems, and mobile apps. I build AI agents and AI memory systems, and I use AI-assisted development every day.

- **AI agents in production:** at WEND Philippines, I led and built the exposure analysis agent and voice assistant for Firewatch Health, a health platform for firefighters.
- **MCP:** I built an internal Slack agent that turns team huddles into work items through a custom MCP server.
- **AI memory:** I built [Kronomind](https://github.com/Enriquez-Johnmark/kronomind), a temporal graph RAG and self-correcting memory system for AI agents.
- **AI-assisted development:** I set my team's standards for working with Claude Code, and I mentor co-workers on using them.

🌐 **Portfolio:** [johnmark.tech](https://www.johnmark.tech/)  
💼 **LinkedIn:** [johnmark-enriquez](https://www.linkedin.com/in/johnmark-enriquez)  
✉️ **Email:** [enriquezjohnmark15@gmail.com](mailto:enriquezjohnmark15@gmail.com)

---

## 🧠 Featured Project: Kronomind

**A temporal graph RAG and self-correcting memory system for AI agents.**

AI agents forget what they learn, or keep using facts that are no longer true. Kronomind records when each fact was true and when it was learned, so an agent can ask:

- What is true now?
- What was true on a given date?
- What did we believe on a given date?

**What it does**

- **Temporal graph RAG:** stores entities and facts with two time axes, and recalls them by meaning and by words, filtered by time.
- **Self-correcting memory:** when new information contradicts a fact, the old fact is ended and linked to its replacement, so the history is kept.
- **Self-healing memory:** checks stored facts against their sources, merges duplicates, and archives unused facts.
- **Works with Claude Code:** runs as an MCP server with six tools.

**How it is tested:** more than 1,400 tests run on every push, on Linux and macOS. In its first benchmark, recall over 10,000 facts took 98.7 ms at the 95th percentile.

**Built with:** TypeScript, SQLite (FTS5, sqlite-vec), Claude API, MCP, Zod, Vitest.

→ [github.com/Enriquez-Johnmark/kronomind](https://github.com/Enriquez-Johnmark/kronomind)

---

## 🤖 More AI Projects

### Nudgewright: Human-Approved Automation Engine

An open-source Rust engine for reminders in which a person approves exactly what gets sent. Every message is sent exactly once, even after a crash, and every action is recorded in an append-only audit log. The AI only words the drafts.

It powers two products:

- **[Kompleto](https://github.com/Enriquez-Johnmark/kompleto):** document and BIR-deadline follow-ups for Philippine bookkeepers.
- **[Balanse](https://github.com/Enriquez-Johnmark/balanse):** polite payment follow-ups for small businesses.

**Built with:** Rust, PostgreSQL, Claude API, with about 127 tests and CI on every push.

→ [github.com/Enriquez-Johnmark/nudgewright](https://github.com/Enriquez-Johnmark/nudgewright)

### Healthcare AI with Human Approval (FHIR R4)

In these four projects, the AI drafts or explains and a person makes the decision. Each one has acceptance criteria proven by tests.

| Project | What it does | Built with |
|---|---|---|
| [Record Access Audit](https://github.com/Enriquez-Johnmark/record-access-audit) | Flags unusual access to patient records for a privacy officer | Python, FastAPI, PostgreSQL, React |
| [Care Message Assistant](https://github.com/Enriquez-Johnmark/care-message-assistant) | Drafts replies to patient messages for clinicians to approve | TypeScript, Fastify, PostgreSQL, React |
| [Care Reminders](https://github.com/Enriquez-Johnmark/care-reminders) | Emails follow-up reminders after a coordinator approves them | Rust, axum, PostgreSQL, React |
| [Lab Report Assistant](https://github.com/Enriquez-Johnmark/lab-report-assistant) | Writes plain-language lab reports that a physician approves | Rust, axum, PostgreSQL, React |

### AI Assistants

- **[Help Assistant](https://github.com/Enriquez-Johnmark/help-assistant):** answers customer questions in Taglish, Tagalog, or English from help pages, with 88% correct answers on 150 test questions. *Python, FastAPI, Claude API, BM25.*
- **[Review Triage Agent](https://github.com/Enriquez-Johnmark/review-triage-agent):** sorts app reviews by cause and drafts replies for approval. *TypeScript, Claude API, MCP, React.*

---

## 💼 Professional Work

**WEND Philippines**

- **Firewatch Health:** I led and built its AI agents, and I develop the web platform and React Native app with the team. *Laravel, PostgreSQL, React, React Native, TypeScript, Deepgram.*
- **DentalRay:** I develop and maintain the dashboards for clinics, radiologists, and admin staff with the team. *PHP, MySQL, JavaScript, Orthanc, OHIF Viewer.*

**Freelance clients**

- **Quality Daily (QOBAL Media GmbH):** iOS and Android app and web app on one shared Supabase backend. *React Native, Expo, React, TypeScript.*
- **JOMIS (Bread By Patty Corp.):** a bakeshop management system for production, sales, and cash. *PHP, CodeIgniter, MariaDB.*

**Personal project**

- **[Aegir](https://github.com/Enriquez-Johnmark/aegir):** a multi-tenant maritime safety and fleet operations workspace with a full audit trail. *Next.js, TypeScript, Supabase, PostgreSQL, Playwright.*

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **AI engineering** | AI agents, temporal graph RAG, AI memory systems, MCP servers, Claude API, Claude Code, OpenAI Codex, custom skills, Deepgram voice AI |
| **Languages** | TypeScript, JavaScript, PHP, Python, Rust, SQL |
| **Backend** | Laravel, Livewire, Inertia.js, CodeIgniter, REST APIs, authentication, job queues |
| **Frontend** | React, Next.js, Tailwind CSS, shadcn/ui, Angular, Vue.js |
| **Mobile** | React Native, Expo, NativeWind |
| **Databases** | PostgreSQL, MySQL/MariaDB, Supabase |
| **Testing** | PHPUnit, Pest, Vitest, Playwright, pytest, CI checks |
| **Infrastructure** | Docker, Linux, Nginx, AWS (S3, CloudFront), DigitalOcean, Linode, Vercel |

---

## 💡 How I Work

- **Rules first:** AI agents work inside written rules, such as `CLAUDE.md`, `AGENTS.md`, and custom skills.
- **Verify, don't trust:** AI output ships only after the tests pass and I have reviewed the code and logic myself.
- **A person decides:** when AI writes something that affects people, someone approves it first.
- **Measure, then keep:** I test whether a feature helps, and I leave it out when it doesn't.
- **Keep it simple:** I choose solutions that fit the real requirements and that others can maintain.

---

## 🤝 Let's Connect

I'm open to senior full-stack and AI engineering roles. Email is the best way to reach me: [enriquezjohnmark15@gmail.com](mailto:enriquezjohnmark15@gmail.com)
