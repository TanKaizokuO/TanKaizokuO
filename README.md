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

### Claims you can check

| Role | Claim | Proof | Known limit |
|---|---|---|---|
| Backend | Relay lost 0 of 2,000 jobs with 8 workers and 1 reaper killed | [CI run](https://github.com/TanKaizokuO/Relay-Durable_Job_Queue/actions/runs/52004050262/job/160790783979) · [test](https://github.com/TanKaizokuO/Relay-Durable_Job_Queue/blob/HEAD/tests/chaos/test_chaos.py) | Single machine |
| Backend | PayFlow's database refuses a ledger transaction that does not balance | [Trigger](https://github.com/TanKaizokuO/PayFlow-Double_Entry_Wallet_Service/blob/HEAD/migrations/versions/0003_ledger.py) · [test](https://github.com/TanKaizokuO/PayFlow-Double_Entry_Wallet_Service/blob/HEAD/tests/integration/test_db_invariants.py) | Not deployed. Claude wrote the code from my spec |
| AI agents | AgentTrace passed 48 of 63 incidents | [Results](https://github.com/TanKaizokuO/AgentTrace-CI_Incident_Diagnosis_Agent/blob/HEAD/docs/evals.md) | 5 of 10 on held-out incidents. One run, AI-written labels |
| Security | TwinSig rejects a token whose post-quantum signature was removed, while a verifier that accepts any valid signature lets it through | [Attack suite](https://github.com/TanKaizokuO/TwinSig-Post_Quantum_JWT_Library/blob/HEAD/attacks/SPEC.md) · [unsafe verifier](https://github.com/TanKaizokuO/TwinSig-Post_Quantum_JWT_Library/blob/HEAD/attacks/naive.py) · [results](https://github.com/TanKaizokuO/TwinSig-Post_Quantum_JWT_Library/blob/HEAD/docs/results/matrix.json) | Experimental and not audited |
| AI search | Hybrid search with reranking put a right paper in the top 10 for 94% of questions | [Results](https://github.com/TanKaizokuO/BioMedical-QA-Claim_Attribution_RAG#the-result-so-far-dev-split-automatic-judge) | 100 development questions, about 2M abstracts |
| Research | Citing while writing beat citing afterwards by 0.140 citation F1 | [Results](https://github.com/TanKaizokuO/BioMedical-QA-Claim_Attribution_RAG/blob/HEAD/docs/harvest/joint_citation_f1_fp05_guided_v4.md) | Largest gap of nine development runs. The judge is a model, and the test set has not been run |

### Engineering Log

<picture><source media="(prefers-color-scheme: dark)" srcset="./wave.svg" /><img src="./wave-light.svg" width="100%" alt="" /></picture>

#### <kbd>Flagship</kbd> &nbsp; Secure AI Agent System

An autonomous coding agent behind a gateway that blocked 23 of 25 red-team attacks, tested with a scripted model that obeys every injected instruction. The two that got through could only edit project files. The gateway, written in Rust, sits in front of [Nakama-Kun](https://github.com/TanKaizokuO/Nakama-Kun-Autonomous_Coding_Agent), a LangGraph coding agent, and handles identity, policy, the kill switch, detections, audit and signed recordings. In the demo a planted prompt injection fools a scripted model at every step: the gateway refuses each call, raises alerts and revokes the task's credentials, and the signed recording of the session still verifies with the gateway stopped.

<kbd>[20/20 task cases and 4/4 fault cases passed](https://github.com/TanKaizokuO/Nakama-Kun-Autonomous_Coding_Agent/actions/runs/48007777664/job/147278043553)</kbd> for the agent in [offline CI replay](https://github.com/TanKaizokuO/Nakama-Kun-Autonomous_Coding_Agent/blob/92ec6934cae53a93d4a5e8e296c4488cf89d298d/bench/README.md), using scripted model responses rather than live inference. The agent is public. The source of the full stack is private, and a download is planned with my portfolio site.

#### <kbd>AI agents</kbd> &nbsp; [AgentTrace-CI_Incident_Diagnosis_Agent](https://github.com/TanKaizokuO/AgentTrace-CI_Incident_Diagnosis_Agent)

An agent that reads a failed CI run or a GitHub issue and proposes a diagnosis with quoted evidence, or says that it cannot tell. It is a LangGraph agent with a cap on tool calls and a token budget, and read-only tools on two MCP servers. It checks what the tools return for planted instructions and drops any quote the tools never returned.

<kbd>[73 golden incidents scored in CI](https://github.com/TanKaizokuO/AgentTrace-CI_Incident_Diagnosis_Agent/blob/HEAD/docs/evals.md)</kbd> before a change can merge. The labels were written by an AI model and have not been checked in depth, so the scores are not independent evidence.

#### <kbd>Deployment</kbd> &nbsp; [Relay-Durable_Job_Queue](https://github.com/TanKaizokuO/Relay-Durable_Job_Queue)

A background-job service packaged with Docker Compose, with retries, crash recovery, and Prometheus metrics. FastAPI accepts the job, Redis Streams carries it across high, normal and low priority queues, and a worker writes its effect and completion row in one PostgreSQL transaction, so a redelivered job cannot repeat that effect. A reaper claims entries left idle by a dead worker, a scheduler promotes delayed and retried jobs, and anything that exhausts its attempts lands in a dead-letter queue you can replay.

<kbd>[0 of 2,000 jobs lost and 0 duplicate effects](https://github.com/TanKaizokuO/Relay-Durable_Job_Queue/blob/HEAD/bench/RESULTS.md#chaos-test)</kbd> in a single-machine test with eight worker kills and one reaper kill. CI repeats it on every push, [most recently on 26 December 2026](https://github.com/TanKaizokuO/Relay-Durable_Job_Queue/actions/runs/52004050262/job/160790783979).

#### <kbd>Full stack</kbd> &nbsp; [Sewa-Setu-AI_Citizen_Services_Portal](https://github.com/TanKaizokuO/Sewa-Setu-AI_Citizen_Services_Portal) &nbsp; <kbd><a href="https://sewa-setu-app.vercel.app">Live demo</a></kbd>

Citizen applications and an officer review queue with evidence-backed document checks. A citizen finds a service by asking in Hindi, applies with a form pre-filled from DigiLocker, and every document is read and cross-checked against that form before submission. Officers then work a queue sorted by predicted SLA-breach risk, where each AI verdict is a per-field match or mismatch they can override, and district administrators see demand forecasts and the cases predicted to breach next.

Placed <kbd>first at the Sewa Setu hackathon</kbd> with a solo, 30-hour prototype that covered three end-to-end application workflows.

<p align="center">
  <a href="https://github.com/TanKaizokuO/Sewa-Setu-AI_Citizen_Services_Portal#-screenshots">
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
  <img alt="Rust" src="https://img.shields.io/badge/Rust-15323f?style=flat-square&logo=rust&logoColor=d9b779" />
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-15323f?style=flat-square&logo=cplusplus&logoColor=d9b779" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDMyIDMyIj48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNMjQgMjFWOWgtMnYxNGg4di0yek0xOCA5aC00YTIgMiAwIDAgMC0yIDJ2MTBhMiAyIDAgMCAwIDIgMmgxdjJhMiAyIDAgMCAwIDIgMmgydi0yaC0ydi0yaDFhMiAyIDAgMCAwIDItMlYxMWEyIDIgMCAwIDAtMi0ybS00IDEyVjExaDR2MTBabS02IDJIMnYtMmg2di00SDRhMiAyIDAgMCAxLTItMnYtNGEyIDIgMCAwIDEgMi0yaDZ2Mkg0djRoNGEyIDIgMCAwIDEgMiAydjRhMiAyIDAgMCAxLTIgMiIvPjwvc3ZnPg%3D%3D" />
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
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNNyA3SDVhMiAyIDAgMCAwLTIgMnY4aDJ2LTRoMnY0aDJWOWEyIDIgMCAwIDAtMi0ybTAgNEg1VjloMm03LTJoLTR2MTBoMnYtNGgyYTIgMiAwIDAgMCAyLTJWOWEyIDIgMCAwIDAtMi0ybTAgNGgtMlY5aDJtNiAwdjZoMXYyaC00di0yaDFWOWgtMVY3aDR2MloiLz48L3N2Zz4%3D" />
</p>

<p>
  <sub><code>AI &amp; AGENTS</code></sub><br />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-15323f?style=flat-square&logo=langchain&logoColor=d9b779" />
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-15323f?style=flat-square&logo=langchain&logoColor=d9b779" />
  <img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZDliNzc5IiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0xNS44NSAxNy4xMmMtMi4wOS45MjQtNC4zNS41NDUtNS4yMy4yNGMwIC4yMS0uMDEuODUtLjA0OCAxLjc4Yy0uMDM4LjkyLS4zMzIgMS41MC0uNDc1IDEuNjhjLjAxNi41Ny4wMjkgMS44My0uMDQ3IDIuMjZhMS45MyAxLjkzIDAgMCAxLS40NzYuOTFIOC4yOWMuMTE0LS41NzcuNTUtLjk0Ni43Ni0xLjA1Yy4xMTQtMS4xOS0uMTEtMi4yMi0uMjM4LTIuNTljLS4xMjYuNDQtLjQzNyAxLjQ5LS42NjUgMi4wNmE2LjQgNi40IDAgMCAxLS43MTMgMS4yOWgtLjk1MWMtLjA0OC0uNTc4LjI3LS43Ny40Ny0uNzdjLjA5NS0uMTc3LjMyLS43MzEuNDctMS41NGMuMTUyLS44MDctLjA2NC0yLjMyLS4xOS0yLjk4di0yLjA2Yy0xLjUyLS44MTgtMi4wOS0xLjYzLTIuNDctMi41NWMtLjMwNC0uNzMtLjIyMi0xLjg0LS4xNDItMi4zMGMtLjA5Ni0uMTc2LS4zNzMtLjYyNS0uNDc2LTEuMjVjLS4xNDItLjg2Ni0uMDYzLTEuNDkgMC0xLjgyYy0uMDk1LS4wOTYtLjI4NS0uNTg3LS4yODUtMS43OGMwLTEuMTkuMzQ5LTEuODEuNTIzLTEuOTd2LS41MjljLS42NjYtLjA0OC0xLjMzLS4zMzYtMS43MS0uNzIxYy0uMzgtLjM4NS0uMDk1LS45NjIuMTQtMS4xNWMuMjM4LS4xOTMuNDctLjA0OS44MC0uMTQ1cy42MTgtLjE5Mi43Ni0uNDhDNC41MSAxLjQwIDQuMjguNDQ4IDQuMTYgMGMuNTcuMDcuOTM1LjU3IDEuMDQuODE4VjBjLjcxMy4zMyAxLjk5IDEuMTUgMi40MiAyLjkzYy4zNDIgMS40Mi41ODYgNC40MC42NjUgNS43MmMxLjgyLjAxNiA0LjEzLS4yNiA2LjIyLjE5M2MxLjkwLjQxMiAyLjc1IDEuMjUgMy43NSAxLjI1Yy45OTkgMCAxLjU3LS41NzcgMi4yOC0uMDk2Yy43MTQuNDggMS4wOSAxLjgyLjk5OSAyLjgzYy0uMDc2LjgwLS42OTcgMS4wNy0uOTk4IDEuMTBjLS4zOCAxLjI3IDAgMi40OC4yMzcgMi45M3YxLjgyYy4xMTEuMTYuMzMuNjU1LjMzIDEuMzRjMCAuNjkzLS4yMjIgMS4xNS0uMzMzIDEuMjljLjE5IDEuMDctLjA4IDIuMTgtLjIzOCAyLjU5aC0xLjI4Yy4xNTItLjM4NS40MS0uNDgxLjUyLS40ODFjLjIyOC0xLjE5LjA2My0yLjI5LS4wNDgtMi42OWMtLjcyMi0uNDI0LTEuMTgtMS4xNy0xLjMzLTEuNDljLjAxNi4yNy0uMDI5IDEuMDItLjMzMyAxLjg3cy0uNzYgMS4zNC0uOTUgMS40OXYxLjAxaC0xLjI4YzAtLjYxNS4zNC0uNzM3LjUyLS43MjFjLjIyMi0uNC43Ni0xLjAxLjc2LTIuMjFjMC0xLjAxLS43MTMtMS40OS0xLjIzLTIuNDBjLS4yNDgtLjQzNC0uMTI3LS45NzgtLjA0Ny0xLjIweiIvPjwvc3ZnPg%3D%3D" />
  <img alt="MCP" src="https://img.shields.io/badge/MCP-15323f?style=flat-square&logo=modelcontextprotocol&logoColor=d9b779" />
  <img alt="RAG" src="https://img.shields.io/badge/RAG-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNMTQgMkg2YTIgMiAwIDAgMC0yIDJ2MTZhMiAyIDAgMCAwIDIgMmg3Yy0uNDEtLjI1LS44LS41Ni0xLjE0LS45Yy0uMzMtLjMzLS42MS0uNy0uODYtMS4xSDZWNGg3djVoNXYxLjE4Yy43MS4xNiAxLjM5LjQzIDIgLjgyVjh6bTYuMzEgMTYuOWMxLjMzLTIuMTEuNjktNC45LTEuNC02LjIyYy0yLjExLTEuMzMtNC45MS0uNjgtNi4yMiAxLjRjLTEuMzQgMi4xMS0uNjkgNC44OSAxLjQgNi4yMmMxLjQ2LjkzIDMuMzIuOTMgNC43OS4wMkwyMiAyMy4zOUwyMy4zOSAyMnptLTMuODEuMWEyLjUgMi41IDAgMCAxLTIuNS0yLjVhMi41IDIuNSAwIDAgMSAyLjUtMi41YTIuNSAyLjUgMCAwIDEgMi41IDIuNWEyLjUgMi41IDAgMCAxLTIuNSAyLjUiLz48L3N2Zz4%3D" />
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
  <img alt="pgvector" src="https://img.shields.io/badge/pgvector-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNMiAzdjZoMi45NWwyIDZINnY2aDZ2LTQuNTlMMTcuNDEgMTFIMjJWNWgtNnY0LjU3TDEwLjU5IDE1SDkuMDZsLTItNkg4VjNNNCA1aDJ2Mkg0bTE0IDBoMnYyaC0yTTggMTdoMnYySDhaIi8%2BPC9zdmc%2B" />
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-15323f?style=flat-square&logo=mongodb&logoColor=d9b779" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-15323f?style=flat-square&logo=redis&logoColor=d9b779" />
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-15323f?style=flat-square&logo=apachekafka&logoColor=d9b779" />
</p>

<p>
  <sub><code>INFRASTRUCTURE</code></sub><br />
  <img alt="AWS" src="https://img.shields.io/badge/AWS-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNNy42NCAxMC4zOGMwIC4yNS4wMi40NS4wNy42MmMuMDUuMTIuMTIuMjguMjEuNDZjLjA0LjA0LjA1LjEuMDUuMTVjMCAuMDctLjA0LjEzLS4xMy4ybC0uNDIuMjhjLS4wNi4wNC0uMTIuMDYtLjE3LjA2Yy0uMDcgMC0uMTMtLjA0LS4yLS4xYy0uMDktLjEtLjE3LS4yLS4yNC0uMzFjLS4wNi0uMTEtLjEzLS4yNC0uMi0uMzljLS41Mi42MS0xLjE3LjkyLTEuOTYuOTJjLS41NiAwLTEtLjE2LTEuMzMtLjQ4Yy0uMzItLjMyLS40OS0uNzUtLjQ5LTEuMjljMC0uNTUuMi0xIC42LTEuMzZjLjQxLS4zNC45NS0uNTIgMS42My0uNTJjLjIzIDAgLjQ0LjAyLjcxLjA2Yy4yMy4wMy41LjA4Ljc2LjE0di0uNDhjMC0uNTEtLjEtLjg0LS4zMS0xLjA3Yy0uMjItLjIxLS41Ny0uMy0xLjA4LS4zYy0uMjQgMC0uNDguMDMtLjcyLjA4Yy0uMjUuMDYtLjQ5LjEzLS43Mi4yM2MtLjExLjA0LS4yLjA3LS4yMy4wOGMtLjA1LjAyLS4wOC4wMi0uMTEuMDJjLS4wOSAwLS4xNC0uMDYtLjE0LS4ydi0uMzNjMC0uMS4wMS0uMTguMDUtLjIzcS4wNDUtLjA3NS4xOC0uMTJjLjI0LS4xNC41MS0uMjQuODQtLjMyYTQgNCAwIDAgMSAxLjA0LS4xM3ExLjE4IDAgMS43NC41NGMuMzcuMzYuNTUuOTEuNTUgMS42NHYyLjE1em0tMi43IDEuMDJjLjIyIDAgLjQ0LS4wNC42OC0uMTJzLjQ1LS4yMy42My0uNDNjLjExLS4xMy4xOS0uMjcuMjUtLjQzYzAtLjE2LjA1LS4zNS4wNS0uNTh2LS4yN2MtLjItLjA3LS40LS4wNy0uNjItLjEyYTcgNyAwIDAgMC0uNjItLjA0Yy0uNDUgMC0uNzcuMDktLjk5LjI3cy0uMzIuNDMtLjMyLjc2YzAgLjMyLjA3LjU2LjI0LjcxYy4xNi4xNy4zOS4yNS43LjI1bTUuMzQuNzFhLjYuNiAwIDAgMS0uMjgtLjA2Yy0uMDMtLjA1LS4wOC0uMTQtLjEyLS4yNkw4LjMyIDYuNjVjLS4wNC0uMTUtLjA2LS4yMi0uMDYtLjI3YzAtLjExLjA1LS4xNy4xNi0uMTdoLjY1Yy4xMyAwIC4yMi4wMi4yNi4wN2MuMDYuMDQuMS4xMy4xNC4yNmwxLjExIDQuNGwxLjA0LTQuNGMuMDMtLjEzLjA3LS4yMi4xMy0uMjZjLjA1LS4wNC4xNC0uMDcuMjUtLjA3aC41NWMuMTIgMCAuMjEuMDIuMjYuMDdjLjA1LjA0LjEuMTMuMTMuMjZMMTQgMTFsMS4xNC00LjQ2Yy4wNC0uMTMuMDktLjIyLjEzLS4yNmMuMDYtLjA0LjE0LS4wNy4yNi0uMDdoLjYyYy4xMSAwIC4xNy4wNi4xNy4xN2MwIC4wMy0uMDEuMDctLjAyLjEyYzAgMC0uMDIuMDgtLjA0LjE1bC0xLjYxIDUuMTRjLS4wNC4xNC0uMDguMjEtLjE1LjI2Yy0uMDQuMDQtLjEzLjA3LS4yNC4wN2gtLjU3Yy0uMTMgMC0uMTktLjAyLS4yNy0uMDdhLjQ1LjQ1IDAgMCAxLS4xMi0uMjZMMTIuMjcgNy41bC0xLjAzIDQuMjhxLS4wNDUuMTktLjEyLjI3YS41LjUgMCAwIDEtLjI3LjA2em04LjU1LjE4Yy0uMzMgMC0uNy0uMDQtMS4wMy0uMTJzLS41OS0uMTctLjc2LS4yNmEuNS41IDAgMCAxLS4yMS0uMTlhLjQuNCAwIDAgMS0uMDQtLjE4di0uMzRjMC0uMTQuMDUtLjIuMTUtLjJoLjEyYy4wNCAwIC4xLjA1LjE3LjA4Yy4yMi4xLjQ3LjE4LjczLjIzYy4yNy4wNS41NC4wOC43OS4wOGMuNDIgMCAuNzUtLjA3Ljk3LS4yMmMuMjMtLjE3LjM1LS4zNi4zNS0uNjNjMC0uMTktLjA3LS4zNC0uMTgtLjQ3Yy0uMTItLjEyLS4zNS0uMjQtLjY3LS4zNGwtLjk3LS4zYy0uNDgtLjE2LS44NC0uMzgtMS4wNi0uNjhhMS41OCAxLjU4IDAgMCAxLS4zMy0uOTdjMC0uMjguMDYtLjUyLjE4LS43M2MuMTItLjIyLjI4LS40LjQ2LS41NWMuMjItLjE1LjQ0LS4yNi43MS0uMzRxLjM5LS4xMi44NC0uMTJxLjIxIDAgLjQ1LjAzYy4xNC4wMi4yOC4wNS40Mi4wN2MuMTQuMDQuMjYuMDcuMzguMTFzLjIuMDguMjguMTJjLjA5LjA1LjE2LjEuMi4xNnMuMDYuMTMuMDYuMjJ2LjMycTAgLjIxLS4xNS4yMWMtLjA1IDAtLjE0LS4wMy0uMjYtLjA4Yy0uMzctLjE3LS44LS4yNi0xLjI3LS4yNmMtLjM4IDAtLjY2LjA2LS44OS4xOWMtLjIuMTItLjMxLjMyLS4zMS41OWMwIC4xOS4wNy4zNS4yLjQ3Yy4xMy4xMy4zOC4yNS43My4zN2wuOTUuM2MuNDguMTQuODIuMzYgMS4wMy42NHEuMy40MC4zLjkzYzAgLjI4LS4wNi41NC0uMTcuNzdjLS4xMi4yMi0uMjguNDItLjUuNThjLS4xOS4xNy0uNDQuMjktLjcyLjM4cy0uNjIuMTMtLjk1LjEzbTEuMjUgMy4yNEMxNy44OSAxNy4xNCAxNC43MSAxOCAxMiAxOGMtMy44NSAwLTcuMy0xLjQyLTkuOTEtMy43N2MtLjIxLS4xOS0uMDItLjQ0LjIzLS4yOWMyLjgyIDEuNjMgNi4yOSAyLjYyIDkuODkgMi42MmMyLjQzIDAgNS4xLS41IDcuNTUtMS41NmMuMzctLjE1LjY4LjI2LjMyLjUzTTIxIDE0LjVjLS4yOS0uMzctMS44Ni0uMTgtMi41Ny0uMWMtLjIxLjAzLS4yNC0uMTYtLjA1LS4zYzEuMjUtLjg3IDMuMzEtLjYgMy41NC0uMzNjLjI0LjMtLjA2IDIuMzYtMS4yMyAzLjM0Yy0uMTkuMTUtLjM2LjA3LS4yOC0uMTFjLjI3LS42OC44Ni0yLjE2LjU5LTIuNSIvPjwvc3ZnPg%3D%3D" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-15323f?style=flat-square&logo=docker&logoColor=d9b779" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-15323f?style=flat-square&logo=kubernetes&logoColor=d9b779" />
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-15323f?style=flat-square&logo=terraform&logoColor=d9b779" />
  <img alt="Linux" src="https://img.shields.io/badge/Linux-15323f?style=flat-square&logo=linux&logoColor=d9b779" />
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-15323f?style=flat-square&logo=nginx&logoColor=d9b779" />
</p>

<p>
  <sub><code>TEST &amp; OBSERVE</code></sub><br />
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-15323f?style=flat-square&logo=pytest&logoColor=d9b779" />
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDEyOCAxMjgiPjxwYXRoIGZpbGw9IiNkOWI3NzkiIGQ9Im03Mi4wOCA4Ni4xM2wtLjU5NC0uMTQ0Yy0xMy4xMi0zLjg0LTE1LjE1LTE0LjMxLTE1LjE1LTE0LjMxbDE4LjE4IDUuMDhMODQuMTUgMzkuNzdsLS4xMTYtLjAzMWMtMTEuODAtMy4xNi0xOS42NC04LjY5LTIyLjc0LTExLjI5Yy00LjQtMy42OC02LjMzLTYuMjQtOC4yNC0yLjM3Yy0xLjY4IDMuNDEtMy44MyA4Ljk3LTUuOTIgMTYuNzZjLTQuNTEgMTYuODUtNy44OSA1Mi40MiAyMC4wMiA1OS45MWwuNTcyLjEyem0tMTguODAtMzAuODVzNC40LTYuODQgMTEuODYtNC43MmM3LjQ2IDIuMTIgOC4wNCAxMC4zNyA4LjA0IDEwLjM3em0tOC41MSAyMy40NUwzMS43OCA4Mi40MXMxLjQxLTguMDIgMTAuOTYtMTEuMjFsLTcuMzQtMjcuNTdsLS42MzUuMTljLTkuMTEgMi40NS0xNi40NyAxLjgwLTE5LjU1IDEuMjdjLTQuMzUtLjc1MS02LjYzLTEuNzAtNi40MiAxLjYwYy4xODYgMi45Mi44ODIgNy40NSAyLjQ3IDEzLjQ0YzMuNDUgMTIuOTYgMTQuODUgMzcuOTMgMzYuNDAgMzIuMTNsLjYzNS0uMTk5ek0xOS41NCA2MC4zMWwxNS4zMS00LjAzcy0uNDQ2IDUuODktNi4xOCA3LjQwYy01Ljc0IDEuNTEtOS4xMi0zLjM3LTkuMTItMy4zN3ptODkuODItMTguOTdjLTMuOTguNjk4LTEzLjUzIDEuNTYtMjUuMzMtMS41OWMtMTEuODAtMy4xNi0xOS42NC04LjY5LTIyLjc0LTExLjI5Yy00LjQtMy42OC02LjMzLTYuMjQtOC4yNC0yLjM3Yy0xLjY4IDMuNDEtMy44MyA4Ljk3LTUuOTIgMTYuNzZjLTQuNTEgMTYuODUtNy44OSA1Mi40MiAyMC4wMiA1OS45MWMyNy45MSA3LjQ3IDQyLjc3LTI1LjAxIDQ3LjI4LTQxLjg3YzIuMDgtNy43OCAyLjk5LTEzLjY3IDMuMjUtMTcuNDdjLjI4Ny00LjMwLTIuNjctMy4wNS04LjMyLTIuMDZ6TTUzLjI4IDU1LjI4czQuNC02Ljg0IDExLjg2LTQuNzJjNy40NiAyLjEyIDguMDQgMTAuMzcgOC4wNCAxMC4zN3ptMTguMjEgMzAuNzBjLTEzLjEyLTMuODQtMTUuMTUtMTQuMzEtMTUuMTUtMTQuMzFsMzUuMjUgOS44NWMwLS4wMDItNy4xMSA4LjI1LTIwLjEwIDQuNDVtMTIuNDYtMjEuNTFzNC4zOS02LjgzIDExLjg1LTQuNzFjNy40NiAyLjEyIDguMDQgMTAuMzcgOC4wNCAxMC4zN3pNNTEuNzMgODMuOTN2LTcuMTdsLTE5Ljk0IDUuNjVzMS40Ny04LjU2IDExLjg3LTExLjUxYzMuMTUtLjg5NCA1Ljg0LS44ODggOC4wNi0uNDU5VjQwLjk5aDkuOThjLTEuMDgtMy4zNi0yLjEzLTUuOTQtMy4wMi03Ljc0Yy0xLjQ2LTIuOTctMi45Ni0xLjAwLTYuMzYgMS44NGMtMi4zOSAyLjAwLTguNDUgNi4yNy0xNy41NiA4LjcyYy05LjExIDIuNDUtMTYuNDcgMS44MC0xOS41NSAxLjI3Yy00LjM1LS43NTItNi42My0xLjcwLTYuNDIgMS42MGMuMTg2IDIuOTIuODgyIDcuNDUgMi40NyAxMy40NGMzLjQ1IDEyLjk2IDE0Ljg1IDM3LjkzIDM2LjQwIDMyLjEzYzUuNjItMS41MSA5LjYwLTQuNTEgMTIuMzUtOC4zM2gtOC4zMFptLTMyLjE4LTIzLjYybDE1LjMxLTQuMDNzLS40NDYgNS44OS02LjE4IDcuNDBjLTUuNzQgMS41MS05LjEyLTMuMzctOS4xMi0zLjM3eiIvPjwvc3ZnPg%3D%3D" />
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-15323f?style=flat-square&logo=grafana&logoColor=d9b779" />
  <img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-15323f?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzOC4xNyIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI1NiAxNjEiPjxwYXRoIGZpbGw9IiNkOWI3NzkiIGQ9Im0xMjcuMiAxMDkuNjdsMTkuNDQgMTUuNjJzMTQuODgtMTEuMDUgMjUuODItMTIuNjdjMTEuNDctMS43IDIzLjcyIDQuNjkgMzUuMDYgMTIuMzJjMTcuMTMgMTEuNTIgMzEuNTYgMjYuMTQgMzEuNTYgMjYuMTRMMjU2IDEzNC41MXMtNDYuNTgtNTAuNDctODMuNTItNDUuOTBjLTI0LjIzIDIuOTktNDUuMjcgMjEuMDYtNDUuMjcgMjEuMDYiLz48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJNMTUuOTQgMTMuNDFMMCAzMC45NHM0NC40MSA0MS40NCA3OS4zOCA0MS40NGMxNS45NCAwIDM4LjA0LTEyLjQ4IDU3LjA2LTI4LjcxYzEwLjg0LTkuMjQgMjIuOTUtMTkuNzQgMzUuMDYtMTkuNzRjOC4xNCAwIDE4Ljg4IDQuMzEgMjkuMDEgMTUuNjRjMCAwIDYuNTMtMy45MiAxMC41Mi02LjczYzMuNS0yLjQ3IDguNy02LjY5IDguNy02LjY5Yy0xNC41Ni0xNS41NS0zNS42NC0yNi45MS00OC4yMy0yNS44Yy0yMC40MC4wMDItMzUuMDYgMTIuNzAtNTMuMjQgMjcuMzlTOTIuNDUgNDguNDggNzkuMzggNDguNDhjLTIxLjk5IDAtNjMuNDQtMzUuMDctNjMuNDQtMzUuMDdtMCAxMzMuNTVMMCAxMjkuNDNzNDQuNDEtNDEuNDQgNzkuMzgtNDEuNDRjMTUuOTQgMCAzOC4wNCAxMi40OCA1Ny4wNiAyOC43MWMxMC44NCA5LjI0IDIyLjk1IDE5Ljc0IDM1LjA2IDE5Ljc0YzguMTggMCAxOC44NC00LjQ5IDI5LjAxLTE1Ljk0YzAgMCA2LjExIDMuNzYgOS44OCA2LjM3YzMuODcgMi42OCA5LjU2IDcuMTEgOS41NiA3LjExYy0xNC41NyAxNS42Ny0zNS44MCAyNy4xNi00OC40NSAyNi4wNGMtMjAuNDAtLjAwMy0zMi41MS0xMC44MS01MC42OS0yNS41MGMtMTguMTctMTQuNjktMjguMzctMjIuNjMtNDEuNDQtMjIuNjNjLTIxLjk5IDAtNjMuNDQgMzUuMDYtNjMuNDQgMzUuMDZtMjA3Ljg1LTk0LjA0Yy00LjE0IDIuODYtMTAuODQgNy4wMS0xMC44NCA3LjAxczMuODIgOC4yOCAzLjgyIDE5LjQ0YzAgMTEuMTUtMy41MCAyMC43Mi0zLjUwIDIwLjcyczYuMDAgMy43NSA5Ljg4IDYuMzdjNC4wMiAyLjcyIDEwLjIwIDcuMzMgMTAuMjAgNy4zM3M3LjMzLTE1LjMwIDcuMzMtMzQuNDNjMC0xOS4xMi03LjMzLTMzLjQ3LTcuMzMtMzMuNDdzLTUuNzUgNC4zOC05LjU2IDcuMDEiLz48cGF0aCBmaWxsPSIjZDliNzc5IiBkPSJtMTI4LjE1IDUwLjM3bDE4LjQ5LTE1LjMwczE0Ljg4IDEwLjcwIDI1LjgyIDEyLjMyYzExLjQ3IDEuNyAyMy43Mi00LjY5IDM1LjA3LTEyLjMyYzE3LjEzLTExLjUyIDMxLjU2LTI2LjE0IDMxLjU2LTI2LjE0TDI1NiAyNS41MHMtNDYuNTggNTAuNDctODMuNTIgNDUuOTBjLTI0LjIzLTIuOTktNDQuMzEtMjEuMDQtNDQuMzEtMjEuMDRNODMuNTMgMGMyMy45MSAwIDQzLjk5IDIwLjQwIDQzLjk5IDIwLjQwcy01LjU4IDQuNDAtOS4yNCA3LjMzYy0zLjgxIDMuMDUtOS44OCA3Ljk3LTkuODggNy45N1M5Ny44NyAyNC41NCA4My41MyAyNC41NGMtNS44OCAwLTEzLjUyIDMuNTMtMjEuNjcgMTAuNTJjLTYuMjggNS4zOS0xMi44MyAxMi4wOS0xNy4yMSAyMC40MGMtMy43OSA3LjE4LTUuODUgMTUuNjUtNi4wNSAyNC41NGMtLjI1IDExLjE3IDMuNzAgMjIuODggMTAuMjAgMzIuMmM0LjM1IDYuMjQgOS41NCAxMC45NCAxNC45OCAxNC45OGM3LjA1IDUuMjQgMTQuNDEgOC45MiAxOS43NiA4LjkyYzUuNzEgMCAxMC44NS0xLjk4IDE0LjY2LTMuODJjNi4wNS0zLjUwIDEwLjgzLTcuNjUgMTAuODMtNy42NWwxOC44MSAxNS42MnMtNy42NSA3LjY1LTE4LjE3IDEzLjM5Yy02Ljc5IDMuMzUtMTUuNTMgNi42OS0yNi4xNCA2LjY5Yy0xMC42MCAwLTIyLjkxLTUuNjMtMzQuNDMtMTQuMzRjLTcuNDQtNS42My0xNC43NC0xMi4zMC0yMC40MC0yMC40MGMtOS4yOC0xMy4yNy0xNC4wNi0yOS40MS0xNC4wMy00NS41OGMuMDMyLTE2LjM3IDUuMzEtMzIuNTkgMTQuNjYtNDUuOTBDNDMuOTkgMTQuOTggNjUuNjggMCA4My41MyAwIi8%2BPC9zdmc%2B" />
</p>

<p>
  <sub><code>DEV TOOLS</code></sub><br />
  <img alt="Git" src="https://img.shields.io/badge/Git-15323f?style=flat-square&logo=git&logoColor=d9b779" />
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-15323f?style=flat-square&logo=github&logoColor=d9b779" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-15323f?style=flat-square&logo=githubactions&logoColor=d9b779" />
</p>

### More work

<picture><source media="(prefers-color-scheme: dark)" srcset="./wave.svg" /><img src="./wave-light.svg" width="100%" alt="" /></picture>

**[Hakari-Local_LLM_Supervisor](https://github.com/TanKaizokuO/Hakari-Local_LLM_Supervisor)** &nbsp;<kbd>Go&nbsp;·&nbsp;llama-server&nbsp;·&nbsp;v0.2.0</kbd>\
Go supervisor that serves local GGUF models over Ollama- and OpenAI-compatible APIs. It launches `llama-server` to measure how much of each model fits on the GPU and caches the result for that hardware. If `llama-server` is killed, the next request relaunches it and still gets an answer. [Tested on the CPU only](https://github.com/TanKaizokuO/Hakari-Local_LLM_Supervisor#limitations) so far, not on a real GPU.

**[PayFlow-Double_Entry_Wallet_Service](https://github.com/TanKaizokuO/PayFlow-Double_Entry_Wallet_Service)** &nbsp;<kbd>FastAPI&nbsp;·&nbsp;PostgreSQL&nbsp;·&nbsp;Redis</kbd>\
Wallet service with a double-entry ledger. Every money movement is a pair of entries that sum to zero, written in one transaction with its idempotency answer, outbox event and audit row. Its [history check](https://github.com/TanKaizokuO/PayFlow-Double_Entry_Wallet_Service#how-correctness-is-proven) ran 3,696 events with 17 crashes over 5 seeds and found 0 violations, on one laptop.

**[Retrivex-RAG_Pipeline_Workbench](https://github.com/TanKaizokuO/Retrivex-RAG_Pipeline_Workbench)** &nbsp;<kbd>FastAPI&nbsp;·&nbsp;Next.js&nbsp;·&nbsp;pgvector</kbd>\
Workbench for question answering over your own documents. It chunks, searches and answers with citations, and benchmarks configurations against questions whose relevant passages are known. On held-out documents its recommender [did not beat the fixed default](https://github.com/TanKaizokuO/Retrivex-RAG_Pipeline_Workbench#measured-results) (mean MRR@10 0.773 against 0.792), and the README says so.

**Also:** [ContextPrune-Agent_Context_Pruning](https://github.com/TanKaizokuO/ContextPrune-Agent_Context_Pruning) · [Hue-Wallpaper_Theme_Generator](https://github.com/TanKaizokuO/Hue-Wallpaper_Theme_Generator) · [LLD-Kata-Machine_Coding_Problems](https://github.com/TanKaizokuO/LLD-Kata-Machine_Coding_Problems) · [Research-Assistant-Multi_Source_RAG_Agent](https://github.com/TanKaizokuO/Research-Assistant-Multi_Source_RAG_Agent) · [Project-Sauron-DPDP_Compliance_Auditor](https://github.com/TanKaizokuO/Project-Sauron-DPDP_Compliance_Auditor)
