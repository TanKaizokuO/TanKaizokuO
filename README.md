<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./grand-line.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./grand-line-light.svg" />
    <img src="./grand-line-light.svg" width="100%" alt="Tanishq Bhattacharjee · Grand Line" />
  </picture>
</h1>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./tagline.svg" />
  <img src="./tagline-light.svg" width="374" alt="Full stack · AI agents · Deployment" />
</picture>

I build software whose results you can check. I want users to see why a decision was made, agents to show what they changed, and systems to recover when something fails.

<p>
  <a href="https://www.linkedin.com/in/tanishq-bhattacharjee-44ba7b325/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-15323f?style=flat-square" /></a>
  <a href="mailto:tanishqbhattacharjee03@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-15323f?style=flat-square" /></a>
  <a href="./Tanishq_Bhattacharjee_Resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-15323f?style=flat-square" /></a>
  <a href="#engineering-log"><img alt="Projects" src="https://img.shields.io/badge/Projects-15323f?style=flat-square" /></a>
</p>

> **AI Software Engineer Intern · Agrawal App Pvt. Ltd.**<br />
> <sub>Engineering on [Agrawal App](https://www.agrawal.app), one home for the Agrawal community.</sub>

> **Research Intern · INSA Hauts-de-France (LAMIH)**<br />
> <sub>Verified concept-grounded explanations for visual recognition, with [Dr. Chloé Hiba Alqasir](https://halqasir.github.io/).</sub>

### Engineering Log

<picture><source media="(prefers-color-scheme: dark)" srcset="./wave.svg" /><img src="./wave-light.svg" width="100%" alt="" /></picture>

#### <kbd>Full stack</kbd> &nbsp; [Sewa Setu](https://github.com/TanKaizokuO/sewa-setu) &nbsp; <kbd><a href="https://sewa-setu-app.vercel.app">Live demo</a></kbd>

Citizen applications and an officer review queue with evidence-backed document checks. A citizen finds a service by asking in Hindi, applies with a form pre-filled from DigiLocker, and every document is read and cross-checked against that form before submission. Officers then work a queue sorted by predicted SLA-breach risk, where each AI verdict is a per-field match or mismatch they can override, and district administrators see demand forecasts and the cases predicted to breach next.

Placed <kbd>first at the Sewa Setu hackathon</kbd> with a solo, 30-hour prototype that covered three end-to-end application workflows.

#### <kbd>AI agents</kbd> &nbsp; [nakama](https://github.com/TanKaizokuO/nakama)

A LangGraph coding agent that requires evidence from the workspace and parsed test results before reporting a modifying task as successful. It confines file tools to the workspace, requires approval for risky commands, and shares a task budget across specialists and retries.

<kbd>[20/20 task cases and 4/4 fault cases passed](https://github.com/TanKaizokuO/nakama/actions/runs/48007777664/job/147278043553)</kbd> in [offline CI replay](https://github.com/TanKaizokuO/nakama/blob/92ec6934cae53a93d4a5e8e296c4488cf89d298d/bench/README.md), using scripted model responses rather than live inference.

#### <kbd>Deployment</kbd> &nbsp; [Relay](https://github.com/TanKaizokuO/relay)

A background-job service packaged with Docker Compose, with retries, crash recovery, and Prometheus metrics. FastAPI accepts the job, Redis Streams carries it across high, normal and low priority queues, and a worker writes its effect and completion row in one PostgreSQL transaction, so a redelivered job cannot repeat that effect. A reaper claims entries left idle by a dead worker, a scheduler promotes delayed and retried jobs, and anything that exhausts its attempts lands in a dead-letter queue you can replay.

<kbd>[0 of 2,000 jobs lost and 0 duplicate effects](https://github.com/TanKaizokuO/relay/blob/HEAD/bench/RESULTS.md#chaos-test)</kbd> in a single-machine test with eight worker kills and one reaper kill.

<p align="center">
  <a href="https://github.com/TanKaizokuO/sewa-setu#-screenshots">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./officer-queue-dark.png" />
      <img width="560" src="./officer-queue.png" alt="Sewa Setu officer queue showing application status, document-check results, and deadline risk" />
    </picture>
  </a><br />
  <sub>Sewa Setu officer queue · hackathon demo with synthetic data</sub>
</p>

### My Arsenal

<picture><source media="(prefers-color-scheme: dark)" srcset="./wave.svg" /><img src="./wave-light.svg" width="100%" alt="" /></picture>

<p>
  <sub><code>LANGUAGES</code></sub><br />
  <img alt="Python" src="https://img.shields.io/badge/Python-15323f?style=flat-square&logo=python&logoColor=d9b779" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-15323f?style=flat-square&logo=typescript&logoColor=d9b779" />
  <img alt="Go" src="https://img.shields.io/badge/Go-15323f?style=flat-square&logo=go&logoColor=d9b779" />
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-15323f?style=flat-square&logo=cplusplus&logoColor=d9b779" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-15323f?style=flat-square" />
  <img alt="Bash" src="https://img.shields.io/badge/Bash-15323f?style=flat-square&logo=gnubash&logoColor=d9b779" />
</p>

<p>
  <sub><code>FRONTEND</code></sub><br />
  <img alt="React" src="https://img.shields.io/badge/React-15323f?style=flat-square&logo=react&logoColor=d9b779" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15323f?style=flat-square&logo=nextdotjs&logoColor=d9b779" />
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-15323f?style=flat-square&logo=tailwindcss&logoColor=d9b779" />
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-15323f?style=flat-square&logo=flutter&logoColor=d9b779" />
</p>

<p>
  <sub><code>BACKEND</code></sub><br />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-15323f?style=flat-square&logo=nodedotjs&logoColor=d9b779" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-15323f?style=flat-square&logo=fastapi&logoColor=d9b779" />
  <img alt="Express.js" src="https://img.shields.io/badge/Express.js-15323f?style=flat-square&logo=express&logoColor=d9b779" />
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-15323f?style=flat-square" />
</p>

<p>
  <sub><code>AI &amp; AGENTS</code></sub><br />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-15323f?style=flat-square&logo=langchain&logoColor=d9b779" />
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-15323f?style=flat-square&logo=langchain&logoColor=d9b779" />
  <img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-15323f?style=flat-square" />
  <img alt="MCP" src="https://img.shields.io/badge/MCP-15323f?style=flat-square&logo=modelcontextprotocol&logoColor=d9b779" />
  <img alt="RAG" src="https://img.shields.io/badge/RAG-15323f?style=flat-square" />
</p>

<p>
  <sub><code>ML &amp; INFERENCE</code></sub><br />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-15323f?style=flat-square&logo=pytorch&logoColor=d9b779" />
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-15323f?style=flat-square&logo=huggingface&logoColor=d9b779" />
  <img alt="vLLM" src="https://img.shields.io/badge/vLLM-15323f?style=flat-square&logo=vllm&logoColor=d9b779" />
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-15323f?style=flat-square&logo=ollama&logoColor=d9b779" />
</p>

<p>
  <sub><code>DATA</code></sub><br />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-15323f?style=flat-square&logo=postgresql&logoColor=d9b779" />
  <img alt="pgvector" src="https://img.shields.io/badge/pgvector-15323f?style=flat-square" />
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-15323f?style=flat-square&logo=mongodb&logoColor=d9b779" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-15323f?style=flat-square&logo=redis&logoColor=d9b779" />
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-15323f?style=flat-square&logo=apachekafka&logoColor=d9b779" />
</p>

<p>
  <sub><code>INFRASTRUCTURE</code></sub><br />
  <img alt="AWS" src="https://img.shields.io/badge/AWS-15323f?style=flat-square" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-15323f?style=flat-square&logo=docker&logoColor=d9b779" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-15323f?style=flat-square&logo=kubernetes&logoColor=d9b779" />
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-15323f?style=flat-square&logo=terraform&logoColor=d9b779" />
  <img alt="Linux" src="https://img.shields.io/badge/Linux-15323f?style=flat-square&logo=linux&logoColor=d9b779" />
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-15323f?style=flat-square&logo=nginx&logoColor=d9b779" />
</p>

<p>
  <sub><code>TEST &amp; OBSERVE</code></sub><br />
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-15323f?style=flat-square&logo=pytest&logoColor=d9b779" />
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-15323f?style=flat-square" />
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-15323f?style=flat-square&logo=grafana&logoColor=d9b779" />
  <img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-15323f?style=flat-square" />
</p>

<p>
  <sub><code>DEV TOOLS</code></sub><br />
  <img alt="Git" src="https://img.shields.io/badge/Git-15323f?style=flat-square&logo=git&logoColor=d9b779" />
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-15323f?style=flat-square&logo=github&logoColor=d9b779" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-15323f?style=flat-square&logo=githubactions&logoColor=d9b779" />
</p>

### More work

<picture><source media="(prefers-color-scheme: dark)" srcset="./wave.svg" /><img src="./wave-light.svg" width="100%" alt="" /></picture>

**[hakari](https://github.com/TanKaizokuO/hakari)** &nbsp;<kbd>Go&nbsp;·&nbsp;llama-server</kbd>\
Go supervisor that serves local GGUF models over Ollama- and OpenAI-compatible APIs. It launches `llama-server` to measure how much of each model fits on the GPU and caches the result for that hardware.

**[Project Sauron](https://github.com/TanKaizokuO/Project-Sauron)** &nbsp;<kbd>0.900&nbsp;F1&nbsp;·&nbsp;DPDP&nbsp;Act&nbsp;2023</kbd>\
Privacy auditor that maps source-backed findings to India's DPDP Act 2023 and Rules 2025. It scored **0.900 F1** on the [47-issue OWASP Juice Shop reference used to develop the rules](https://github.com/TanKaizokuO/Project-Sauron/blob/HEAD/accuracy/README.md#published-figures-and-reproduction).

**[hue](https://github.com/TanKaizokuO/hue)** &nbsp;<kbd>Python&nbsp;·&nbsp;GTK4</kbd>\
Python CLI and GTK4 app that turn wallpapers into Linux desktop themes. hue previews palette contrast, applies themes to detected apps, and can restore the original configs.

**Also:** [lld-kata](https://github.com/TanKaizokuO/lld-kata) · [Sibyl SQL](https://github.com/TanKaizokuO/Sibyl_SQL) · [research-assistant](https://github.com/TanKaizokuO/research-assistant) · [contextprune](https://github.com/TanKaizokuO/contextprune)
