<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./grand-line.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./grand-line-light.svg" />
    <img src="./grand-line-light.svg" width="100%" alt="Tanishq Bhattacharjee · Grand Line" />
  </picture>
</h1>

**Full stack · AI agents · Deployment**

I build software whose results you can check. I want users to see why a decision was made, agents to show what they changed, and systems to recover when something fails.

[LinkedIn](https://www.linkedin.com/in/tanishq-bhattacharjee-44ba7b325/) · [Email](mailto:tanishqbhattacharjee03@gmail.com) · [Projects](#engineering-log)

**Research Intern · INSA Hauts-de-France (LAMIH)** — Verified concept-grounded explanations for visual recognition, with [Dr. Chloé Hiba Alqasir](https://halqasir.github.io/).

## Engineering Log

### Full stack · [Sewa Setu](https://github.com/TanKaizokuO/sewa-setu)

**Built:** Citizen applications and an officer review queue with evidence-backed document checks.\
**Proof:** Placed **first at the Sewa Setu hackathon** with a solo, 30-hour prototype that covered three end-to-end application workflows.

### AI agents · [nakama_kun](https://github.com/TanKaizokuO/nakama_kun)

**Built:** A LangGraph coding agent with a separate verifier.\
**Proof:** Final reports use [files observed on disk and parsed test results](https://github.com/TanKaizokuO/nakama_kun/blob/HEAD/docs/design/REPORTING_VALIDATION.md), not the agent’s recollection of what it ran.

### Deployment · [Relay](https://github.com/TanKaizokuO/relay)

**Built:** A background-job service packaged with Docker Compose, with retries, crash recovery, and Prometheus metrics.\
**Proof:** [0 of 2,000 jobs lost and 0 duplicate effects](https://github.com/TanKaizokuO/relay/blob/HEAD/bench/RESULTS.md#chaos-test) in a single-machine test with eight worker kills and one reaper kill.

<p align="center">
  <a href="https://github.com/TanKaizokuO/sewa-setu#-screenshots"><img width="560" src="./officer-queue.png" alt="Sewa Setu officer queue showing application status, document-check results, and deadline risk" /></a><br />
  <sub>Sewa Setu officer queue · hackathon demo with synthetic data</sub>
</p>

## My Arsenal

**Build:** TypeScript, React, Next.js, Python, FastAPI, PostgreSQL\
**Agents:** LangGraph, PyTorch, RAG, MCP\
**Run:** Go, Redis, Docker, Linux, AWS

## More work

- **[llm-server](https://github.com/TanKaizokuO/llm-server)** — Go supervisor that serves local GGUF models over Ollama- and OpenAI-compatible APIs. It launches `llama-server` to measure how much of each model fits on the GPU and caches the result for that hardware.
- **[Project Sauron](https://github.com/TanKaizokuO/Project-Sauron)** — Privacy auditor that maps source-backed findings to India's DPDP Act 2023 and Rules 2025. It scored **0.900 F1** on the [47-issue OWASP Juice Shop reference used to develop the rules](https://github.com/TanKaizokuO/Project-Sauron/blob/HEAD/accuracy/README.md#published-figures-and-reproduction).
- **[hue](https://github.com/TanKaizokuO/hue)** — Python CLI and GTK4 app that turn wallpapers into Linux desktop themes. hue previews palette contrast, applies themes to detected apps, and can restore the original configs.

**Also:** [lld-kata](https://github.com/TanKaizokuO/lld-kata) · [Sibyl SQL](https://github.com/TanKaizokuO/Sibyl_SQL) · [research-assistant](https://github.com/TanKaizokuO/research-assistant) · [contextprune](https://github.com/TanKaizokuO/contextprune)
