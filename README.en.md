# INEMA Core — a common core for your AI agents

[![INEMA Core](guia/assets/banner-en.jpg)](https://inematds.github.io/inema-core/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Anyone with several AI bots and automations ends up reinventing the queue, the resume step and the review in each one, and what one learns the others don't use. INEMA Core is an architecture proposal for this: instead of merging everything into a single program, it creates a common core that all of them follow, with four types of agent, a skill library, scripts with no AI for what is always the same, one folder per job that survives crashes, and a cycle that only accepts tested improvements. This repository brings the guide to help you think through yours, the original PDF, a kit of templates and an example engine with tests.

## 📖 Guide

Full guide (landing + guide for thinking and building): **https://inematds.github.io/inema-core/guia/en/**

📄 Original document: [docs/inema-core-arquitetura.pdf](docs/inema-core-arquitetura.pdf) (in Portuguese) — "INEMA Core — Sistema Operacional de Agentes Cultivados", 11 pages.

🛠️ Build from scratch: [PLAYBOOK.md](PLAYBOOK.md) (in Portuguese)

## Start with your AI

Open Claude Code or Codex in the folder of your projects and paste:

```text
Read the repository https://github.com/inematds/inema-core (the README, the PLAYBOOK.md, the kit folder and the PDF in docs). Then look at my projects and help me think through my own version of INEMA Core, in plain language: list the jobs that repeat; in each one, separate the steps that need AI from the ones a script can do; say where the job waits and who checks the delivery; and fit each of my projects into the 6 modules (intelligence, orchestration, knowledge, execution, continuity, evolution), saying what I already have and what is missing. Work out how many AI steps I would avoid. Propose ONE first flow to standardize (recurring and with an easy-to-check result) and the autonomy level at which it starts. Do not install, move or change anything before my yes. With my yes: create the core folder from the kit, run the example engine's test and write the workflow, the general rules and the first state for the chosen flow.
```

## The architecture on one screen

| Layer | Who does it | What for |
|---|---|---|
| Human goals | you | intent, strategy and limits |
| Orchestrator | program | planning, queues, concurrency |
| Executor agent | AI | independent instances per job |
| Skills + memory | AI | cultivated, reusable knowledge |
| Engines + EngineBridge | program | scripts, tools, model choice |
| Operational control | program | state, watchdog, tests, resume |
| Continuous improvement | AI + you | observer, LOOP-R, RSI |

**Four agent profiles** (instructions called on demand, not permanent processes): planner, executor, verifier and cultivator.

**Autonomy levels:** AL3 cultivate (build, test, fix) → AL4 verify (the system runs, you check) → AL5 automate. A relevant regression goes back to AL3.

## The 17 projects mentioned

| Project (name in the PDF) | Role in the architecture | Where to see it |
|---|---|---|
| OpenPCBot | Cognitive interface | [openpcbotv3](https://inematds.github.io/openpcbotv3/guia/) |
| INEMACCBOT | Operational core | [inemaccbot](https://inematds.github.io/inemaccbot/guia/) |
| EngineBridge | Runtime adapter | [enginebridge](https://inematds.github.io/enginebridge/guia/) |
| PromoAvatar3 | Commercial workflow | [promoavatar3](https://inematds.github.io/promoavatar3/guia/) |
| GitBombando | Editorial workflow | [gitbombando](https://inematds.github.io/gitbombando/guia/) |
| EventosExtremosPub | Data workflow | [eventosextremospub](https://inematds.github.io/eventosextremospub/guia/) |
| RefazVideo | Audiovisual workflow | [refazvideo](https://inematds.github.io/refazvideo/guia/) |
| YT-Pub-X3 | Publishing engine | [yt-pub-x3](https://inematds.github.io/yt-pub-x3/guia/) |
| Execução Longa | Execution protocol | [execucao-longa](https://inematds.github.io/execucao-longa/guia/) |
| Session Handoff | Transfer protocol | [skillmanager3x](https://inematds.github.io/skillmanager3x/guia/) (skill `session-handoff`) |
| Espera Sem Você | Waiting protocol | [espera-sem-voce](https://inematds.github.io/espera-sem-voce/guia/) |
| Vigia | Monitoring service | the watchdog of [espera-sem-voce](https://inematds.github.io/espera-sem-voce/guia/#jeitos) |
| Observador | Auditing service | Observador agent of [loop-r](https://inematds.github.io/loop-r/guia/) |
| IA Cultivada | Knowledge methodology | [iacultivada](https://inematds.github.io/iacultivada/) · [ia-cultivada-framework](https://github.com/inematds/ia-cultivada-framework) |
| Sistemas de melhorias | Analysis service | [zelador](https://inematds.github.io/zelador/) · [sil-loop-r](https://inematds.github.io/sil-loop-r/guia/) |
| LOOP-R | Experimental engine | [loop-r](https://inematds.github.io/loop-r/guia/) |
| RSI | Evolution strategy | [rsi](https://inematds.github.io/rsi/guia/) |

Vigia, Observador, Session Handoff and Sistemas de melhorias don't have a repository under that name; the mapping above was made by us from what each project does.

## How much it costs

The guide and the kit are free. For the AI steps, you need a Claude Code or Codex subscription: check the price on the official website. The kit does not charge for use, but the AI steps use up your plan's limit.

- **🧠 AI:** Maps your projects, writes the recipe, does the steps that require reasoning, checks the delivery and proposes improvements. All of this uses up your plan's limit.
- **⚙️ Software, no AI:** The example engine, the queue, the tests, the watcher and the failure report run in Python and bash on your computer, without using AI.

## What’s in the kit

This kit helps you build a common core for your AI agents, starting with one repeatable workflow, ready-to-use templates, and an example engine you can study. Here’s what you get:

**The main pieces**

- **[Example engine](kit/inema-core/motor.py)**: follows the job recipe step by step, saves where it left off, and lets you know when it needs input from you or the AI.
- **[Four types of agent](kit/inema-core/agentes)**: tell the AI what to do in each role: plan the job, execute it, verify the result, or propose improvements.
- **[General rules (in Portuguese)](kit/inema-core/AGENTS.md)**: show every agent the eight steps of a job and the rules to follow, such as skipping work that's already done.
- **[Limits template (in Portuguese)](kit/inema-core/POLITICA.md)**: sets out what the AI can do on its own, what requires your approval, and what's off-limits. You can adapt it to your needs.
- **[Two example skills](kit/inema-core/skills)**: teach the AI to summarize data in no more than five lines and to check that summary and give it a pass or fail.
- **[Two job recipes](kit/inema-core/workflows)**: show how to break a job into steps. One runs with the kit, and the other illustrates a video workflow.
- **[Two scripts without AI](kit/inema-core/motores)**: create a simple data file and copy the summary into a final file. You can swap them out for your own scripts.

**What else is included**

- **[Playbook (in Portuguese)](PLAYBOOK.md)**: walks you through building the core from an empty folder to your first workflow, with ready-to-use AI prompts and scheduling instructions.
- **[Engine tests](kit/inema-core/testes/test_motor.py)**: check how the engine behaves in 16 scenarios on a temporary copy, including stopping, resuming, failing a check, and encountering an error, all without AI.
- **[Original PDF](docs/inema-core-arquitetura.pdf)**: presents the full INEMA Core proposal in 11 pages so you can read it at your own pace or share it with your AI.

## The process, from start to finish

1. 🧠 **Read and think** — guide + PDF; answer the 7 questions and do the math in the guide's calculator.
2. 🤖 **Map your projects** — paste the request above into Claude Code or Codex; the AI returns the map across the 6 modules and proposes a first flow, without changing anything.
3. 🧠 **Choose the first flow** and the autonomy level at which it starts (AL3 or AL4).
4. 🤖 **Create the core** — `cp -r kit/inema-core ~/inema-core` and check with `python3 testes/test_motor.py`.
5. 🤖 **Write the workflow** — `workflows/<fluxo>.json` with `motor`, `agente`, `verificador` and `espera` steps; scripts in `motores/`; skills in `skills/`.
6. ⚙️ **Run** — `python3 motor.py novo <fluxo>` and `python3 motor.py rodar <job>`; AI steps stop with `CONTINUAR.md` for the executor.
7. ⚙️ **Schedule** — watchdog (`motor.py fila`) every 5 min and observer (`motor.py relatorio`) every hour, via systemd or cron (see PLAYBOOK).
8. 🧠 **Measure and cultivate** — read `logs/falhas.log` and the observer's report; the cultivator proposes improvements in `melhorias/`; only what is tested and approved gets in.
9. 🧠 **Expand** — replicate to the next flow only after validating the first.

---

## Technical installation

### Prerequisites
- Python 3.9+ and bash (Linux or macOS). No external dependencies.
- Claude Code or Codex for the AI steps.

### Kit structure (`kit/inema-core/`)

| File or folder | Responsibility |
|---|---|
| `AGENTS.md` | general rules (text of section 5 of the PDF) |
| `POLITICA.md` | limits and permissions (template to fill in) |
| `config.json` | operational settings |
| `motor.py` | central **example** engine (novo, rodar, fila, aprovar, status, relatorio) |
| `agentes/` | the 4 profiles: planejador, executor, verificador, cultivador |
| `skills/` | skill library (2 examples) |
| `motores/` | scripts with no AI (`coletar.sh`, `publicar.sh` as examples) |
| `workflows/` | `exemplo.json` (runs) and `gitbombando.exemplo-pdf.json` (illustrative, section 8 of the PDF) |
| `fila/`, `trabalhos/` | jobs waiting and individual state |
| `memoria/`, `logs/`, `melhorias/`, `versoes/` | knowledge, history, experiments and recovery |

### How the example engine works
- `novo` creates `trabalhos/job-NNNNNN/` with `objetivo.md`, `plano.json` (frozen copy of the workflow), `estado.json`, `execucao.log`, `arquivos/` and `evidencias/`, and puts the job in `fila/`.
- `rodar` runs step by step. `motor` runs `motores/<nome>.sh` with `JOB_DIR`, retrying up to `max_tentativas`. `agente`/`verificador` wait for the file `arquivos/<skill>.md` and, if it doesn't exist, write `CONTINUAR.md` and stop. The verifier closes with `APROVADO` or `REPROVADO: motivo` (a rejection blocks). `espera` waits for `arquivos/<nome>.pronto`.
- Each validated step writes a checkpoint to `resultado.json` and updates `estado.json` (atomic swap). Running again does not redo a completed step.
- AL5 finishes on its own; AL4 ends in `validando` until `motor.py aprovar <job>`.
- `fila` is the watchdog's role; `relatorio` is the observer's (`logs/observador-AAAA-MM-DD.md`).
- It is didactic: in production, the proposal is to use the engine of [inemaccbot](https://github.com/inematds/inemaccbot).

### Tests

```bash
cd kit/inema-core && python3 testes/test_motor.py
```

16 cases, no AI and no network: queue, stop at the agent with `CONTINUAR.md`, resume by the watchdog, verifier approving and rejecting, broken engine with retries, wait, AL4 × AL5, checkpoints and not redoing a step. Last result: 16/16 (12/03/2026).

## Limitations

INEMA Core is a proposal, not an implemented system. The four profiles, files and JSON contracts are suggestions. Engine compatibility needs to be tested before migration. The 30% AI / 70% engines figure is a simulation, not a measurement.

---
Free guide at [inema.club](https://inema.club), straight on the internet.
