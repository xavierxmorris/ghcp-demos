# GHCP Demo Suite

Twenty-three focused demos and labs (00–22) showcasing **GitHub Copilot** across its key surfaces —
from comment-driven completions, through the autonomous coding agent, out to MCP
servers, hosted agents on Microsoft Foundry, mainframe modernisation, CI modernization,
enterprise AI Credit cost controls, service-owned agent orchestration, cross-platform identity,
an issue-opened cloud-agent proof, a 30-minute enterprise governance/usage/security briefing,
an agent-driven .NET Framework to .NET 10 upgrade with an executable behaviour contract,
and an end-to-end agentic SDLC on GitHub with a control tower over every agent run.
Demos 00–14 and 16–22 have self-contained repos; demo 15 is an operator guide in
this index. Choose a learning path rather than assuming every participant needs
to complete the entire sequence.

| # | Difficulty | Repo | What it teaches |
|---|------------|------|-----------------|
| 00 | ⭐         | [`ghcp-demo-00-design-to-clickthrough`](https://github.com/xavierxmorris/ghcp-demo-00-design-to-clickthrough) | Copilot for **non-developers** — a one-page BRD becomes a clickable app, then the BRD changes and the app follows |
| 01 | ⭐         | [`ghcp-demo-01-hello-completions`](https://github.com/xavierxmorris/ghcp-demo-01-hello-completions) | Ghost-text completions, comment-driven coding |
| 02 | ⭐⭐       | [`ghcp-demo-02-python-quickfix`](https://github.com/xavierxmorris/ghcp-demo-02-python-quickfix) | Chat-assisted root-cause analysis, regression tests, and accurate documentation |
| 03 | ⭐⭐⭐     | [`ghcp-demo-03-todo-api-ts`](https://github.com/xavierxmorris/ghcp-demo-03-todo-api-ts) | Multi-file scaffolding with Chat; iterative prompt refinement |
| 04 | ⭐⭐⭐     | [`ghcp-demo-04-copilot-cli-toolkit`](https://github.com/xavierxmorris/ghcp-demo-04-copilot-cli-toolkit) | The Copilot **CLI** — terminal agent + `gh` workflows |
| 05 | ⭐⭐⭐⭐   | [`ghcp-demo-05-agents-md-customization`](https://github.com/xavierxmorris/ghcp-demo-05-agents-md-customization) | `AGENTS.md`, `copilot-instructions.md`, path-scoped rules, prompt files |
| 06 | ⭐⭐⭐⭐⭐ | [`ghcp-demo-06-coding-agent-and-review`](https://github.com/xavierxmorris/ghcp-demo-06-coding-agent-and-review) | Copilot **cloud agent** (formerly coding agent), Issue → PR, and separate **code review** |
| 07 | ⭐⭐⭐⭐⭐ | [`ghcp-demo-07-foundry-hosted-agents`](https://github.com/xavierxmorris/ghcp-demo-07-foundry-hosted-agents) | Copilot as pair-programmer for **hosted agents on Azure AI Foundry** — tool calling, grounding, deploy, evaluate, CI/CD |
| 08 | 📄 (reading) | [`ghcp-demo-08-foundry-control-plane-vs-foundry-local`](https://github.com/xavierxmorris/ghcp-demo-08-foundry-control-plane-vs-foundry-local) | **Copilot as a research tool** — a sourced brief where every claim is traced to first-party docs |
| 09 | ⭐⭐⭐⭐   | `ghcp-demo-09-figma-design-to-code` 🔒 | **MCP servers** in Copilot CLI — fixture replay, Figma access, and an assessed static HTML/CSS conversion |
| 10 | ⭐         | [`ghcp-demo-10-ato-brd-to-clickthrough`](https://github.com/xavierxmorris/ghcp-demo-10-ato-brd-to-clickthrough) | A BRD becomes a click-through app **and** a traced test pack that runs itself — separate BA and **tester** tracks |
| 11 | ⭐⭐⭐     | [`ghcp-demo-11-excel-merge-agent`](https://github.com/xavierxmorris/ghcp-demo-11-excel-merge-agent) | A **committed agent**, not a chat transcript — the agent edits YAML, deterministic Python moves the data |
| 12 | ⭐⭐⭐     | [`ghcp-demo-12-cobol-c-interop`](https://github.com/xavierxmorris/ghcp-demo-12-cobol-c-interop) | COBOL ↔ **C interop** with an explicit ABI boundary, proven on both build paths |
| 13 | ⭐⭐⭐⭐   | [`ghcp-demo-13-modernize-legacy-cobol-app`](https://github.com/xavierxmorris/ghcp-demo-13-modernize-legacy-cobol-app) | COBOL → **Node.js, Java 25, and .NET 10** with one executable **golden-master parity harness** |
| 14 | ⭐⭐⭐⭐   | [`ghcp-demo-14-jenkins-to-github-actions-hackathon`](https://github.com/xavierxmorris/ghcp-demo-14-jenkins-to-github-actions-hackathon) 🔒 | **Jenkins modernization hackathon** — synthetic triage, policy-gated reusable Actions drafts, optional Copilot advice, and human review |
| 15 | 📄 (operator-led) | [Cost centres and AI Credit budgets](demo-15-cost-centre-ai-credits.md) | Enterprise teams, shared alert-only and inherited hard per-user budgets, precedence, redacted evidence, and rollback in **GB18030-Action** |
| 16 | ⭐⭐⭐⭐   | [`ghcp-demo-16-copilot-agent-migration-orchestrator`](https://github.com/xavierxmorris/ghcp-demo-16-copilot-agent-migration-orchestrator) | **Service-owned agent orchestration** — GitHub App discovery and issue creation, managed-user Copilot assignment, idempotency, and human review |
| 17 | ⭐⭐⭐⭐   | [`ghcp-demo-17-agency-plugin-evals`](https://github.com/xavierxmorris/ghcp-demo-17-agency-plugin-evals) | **Agency plugin evals** — authored scenarios for skill routing, MCP tool selection, custom-agent policy behavior, negative cases, and two-tier CI |
| 18 | ⭐⭐⭐⭐   | [`ghcp-demo-18-entra-github-agent-identity`](https://github.com/xavierxmorris/ghcp-demo-18-entra-github-agent-identity) | **Build an identity broker with Copilot** — why Entra, GitHub App and Key Vault have separate roles; durable operations, headless workloads, delegated users, and a real admin-permission boundary |
| 19 | ⭐⭐⭐   | [`ghcp-demo-19-issue-to-cloud-agent`](https://github.com/xavierxmorris/ghcp-demo-19-issue-to-cloud-agent) | **Issue to cloud agent, then enterprise design** — verified synthetic issue/PR path, runnable offline trust-lane/admission rehearsal, durable duplicate protection, and a detailed design-and-why walkthrough |
| 20 | ⭐⭐⭐⭐ | [`ghcp-demo-20-copilot-governance-usage-security`](https://github.com/xavierxmorris/ghcp-demo-20-copilot-governance-usage-security) | **Enterprise Governance, Usage & Security (30-min demo)** — multi-org policy conflicts, Oct 22 default-feature cutover, Usage Metrics NDJSON & adoption cohorts, two-rule budgets, content-exclusion boundaries, and 30 discovery questions |
| 21 | ⭐⭐⭐ | [`ghcp-demo-21-modernize-dotnet-tax-app`](https://github.com/xavierxmorris/ghcp-demo-21-modernize-dotnet-tax-app) | **Upgrade a .NET Framework app with the Copilot upgrade agent, then prove it** — a runnable rebuild of the dotnet team's video: an ASP.NET MVC 5 Tax App goes to .NET 10 in VS Code, and a golden master, an HTTP contract and a seeded-regression self-test show whether behaviour survived |
| 22 | ⭐⭐⭐⭐ | [`ghcp-demo-22-agentic-sdlc-control-tower`](https://github.com/xavierxmorris/ghcp-demo-22-agentic-sdlc-control-tower) | **Agentic SDLC on GitHub (40–45 min)** — an Agentic Workflow turns a concept into sub-issues; a local agent's branch is handed off to an org-level cloud agent (`gh agent-task --base`); MCP inside cloud agents (repo settings vs agent profile vs local `mcp.json`, `COPILOT_MCP_*` Agents secrets) with identity at each hop; guardrails and an agentic reviewer gate the PR (a seeded bad PR is blocked); a required-reviewer environment deploys to Pages; a scheduled gh-aw orchestrator dispatches the next ready task; and a control tower gives a data view per agent run; knowledge graph and code graph via MCP at every step |

🔒 = repo is **private** and requires access. Private materials are not
automatically approved for redistribution.

## Continuous integration

See **[CI maintenance](CI.md)** for each demo's actual gate, intentional
workshop failures, dependency-update policy, pinned tooling, and the generated
activity-report workflow. Each standalone repository runs its own CI; the
index does not publish or clone the demos during validation.

## Go deeper

Demos 00–14 and 16–19 have a **`WORKSHOP.md`** linked from their README: a timed
participant lab with repository-specific contracts, prompts, expected outcomes,
negative/boundary cases, troubleshooting, evidence to keep, and explicit limits.
These complement the short demos; they do not replace the starter exercises
with completed solutions.
Demo 15 includes its **10–15 minute presenter track** and **45–60 minute operator
lab** directly in [the guide](demo-15-cost-centre-ai-credits.md); no coding runner
or separate repository is required.

Use **[FACILITATOR-GUIDE.md](FACILITATOR-GUIDE.md)** for all 20 deeper-guide links,
baseline expectations, run-mode differences, and session preparation.

| Learning path | Demos | Learning outcome |
| --- | --- | --- |
| Requirements and acceptance | 00, 10 | Trace a document change to behavior and meaningful assertions |
| Developer foundations | 01-06 | Move from local suggestions to bounded, reviewed agent changes |
| Agents, evidence, and design | 07, 08, 09 | Separate tool correctness, research claims, and MCP/design evidence |
| Data and modernization | 11, 12, 13 | Protect business meaning across rules, ABI boundaries, and language changes |
| CI modernization | 14 | Distinguish source-pattern candidates, policy eligibility, actual AI advice, and human approval |
| Enterprise cost governance | 15 | Separate cost-centre allocation, inherited user limits, independent spending controls, reporting, and recovery |
| Agent-service orchestration | 16 | Separate App installation identity, managed-user task initiation, deterministic routing, and PR review |
| Extension quality and evaluations | 17 | Choose the right eval shape for skills, MCP tools, and custom agents; preserve negative coverage and honest CI evidence |
| Governed agent identity | 18 | Reproduce an Entra-to-GitHub operation broker, explain its design, and distinguish local evidence from live authority |
| Issue-driven cloud-agent proof | 19 | Trace a real issue/task/PR, then rehearse enterprise admission, isolated lane plans and durable replay without cloud resources |
| Agent-driven framework upgrade | 21 | Run the Copilot upgrade agent on a legacy .NET Framework app, then prove the business behaviour survived with a golden master and an HTTP contract, and see what drift looks like |
| Agentic SDLC on GitHub | 22 | Take one feature from concept to tasks, prototype, build, PR and gated deployment with Agentic Workflows and custom agents; give every agent knowledge-graph, code-graph and memory context over MCP; read a data view per agent run |

Demo **00** is the odd one out on purpose: it's aimed at business analysts and
product owners rather than developers, and it needs no toolchain at all.
Demo **08** is a written research brief rather than a hands-on lab — it's here
because "use Copilot to research something and make it checkable" is a real
Copilot workflow.
Demos **10**, **12** and **13** are the modernisation track: a BRD-to-app-plus-tests
lab, a COBOL/C interop boundary, and a COBOL-to-Node.js/Java/.NET migration held honest by a
golden-master parity harness.
Demo **14** is a private, three-build-day hackathon kit with a 90-minute
participant lab. Its offline path never executes Jenkins or generated workflows.
Demo **15** is a documentation-only, operator-led billing lab. Its UI steps and
clearly labelled optional API mutations affect real billing; read-only comparison
is the fallback, not a claim that live enforcement has been tested.
Demo **16** is a public, synthetic orchestration prototype. Its offline path
proves routing and identity separation; its opt-in live workflow needs a
registered App, managed user, protected environment, and disposable target.
Demo **17** is a public, synthetic evaluation workshop. Its hosted CI proves
repository contracts and MCP protocol behavior; model-scored results require a
configured Agency harness and must not be inferred from task generation alone.
Demo **18** is a complete synthetic broker implementation and a documented build
story. Its local/CI gates do not prove live Azure execution: the original setup
stopped at an Entra administrator grant. Start with its
[why/how build guide](https://github.com/xavierxmorris/ghcp-demo-18-entra-github-agent-identity/blob/main/BUILD-GUIDE.md).
Demo **19** is the small issue-trigger proof: raising an owner-authorized,
unassigned issue starts a guarded workflow, which assigns the existing cloud
agent. Its README explains the build in detail. Offline evidence, assignment,
agent execution, a PR, and migration acceptance remain separate facts.
Its `-Enterprise` mode now runs a synthetic policy evaluator and local SQLite
admission ledger: shared/direct/manual routes, runner/CI boundaries, duplicates,
queue limits and a stop switch. Planned execution lanes remain unexecuted.

### Mainframe modernization to Java and .NET

| Goal | Start here | What it establishes |
| --- | --- | --- |
| Keep a rule in COBOL and review its C boundary | [Demo 12](https://github.com/xavierxmorris/ghcp-demo-12-cobol-c-interop) | Source ownership, ABI contracts, and build-path evidence |
| Move original behavior to Java/.NET/Node | [Demo 13 front page](https://github.com/xavierxmorris/ghcp-demo-13-modernize-legacy-cobol-app) | Recorded COBOL observations compared with independent ports |
| Apply the method to mainframe-shaped records | [CardDemo](https://github.com/xavierxmorris/azure-mainframe-modernization-carddemo) | A read-only .NET slice and shared Java/.NET numeric contracts |

Start with the [Copilot value guide](https://github.com/xavierxmorris/ghcp-demo-13-modernize-legacy-cobol-app/blob/main/docs/COPILOT-VALUE.md)
to separate AI assistance from compiler execution, comparison evidence, and
human approval. For a taxation-office context, use the
[original-COBOL evidence pack](https://github.com/xavierxmorris/ghcp-demo-13-modernize-legacy-cobol-app/tree/main/examples/tax-office),
not independently invented tax rules.

CardDemo is a companion repository, not a numbered demo in this suite. The labs
do not claim automatic COBOL conversion, full mainframe parity, a productivity
percentage, or production/compliance certification.

## How to use this repo

This repo is an **index + publishing tooling** repo. Demos 00–14 and 16–19 are standalone
GitHub repos — clone the one you want and follow its README. Demo 15 is
[a guide tracked here](demo-15-cost-centre-ai-credits.md); do not create or publish
a separate repository for it.

```bash
git clone https://github.com/xavierxmorris/ghcp-demo-01-hello-completions.git
```

Rough timings for the original short walkthroughs: **~3 hours** for the core path (demos 01–06), **~6 hours** if you
also do 00, 07 and 09. Demo 08 is a 15-minute read. Demos 10 and 12 each run as a
90-second presenter track or a short hands-on exercise; 11 and 13 are longer
build-and-verify labs.
Demo 15 takes 10–15 minutes to present or 45–60 minutes as an operator lab,
with setup and delayed billing reports/alerts outside those estimates.
Demo 16 takes about five minutes to present offline or 60–75 minutes as an
identity, idempotency, and service-design workshop. Live setup is additional.
Demo 17 takes about ten minutes to present or 60 minutes as a plugin-evaluation
workshop. Harness installation and model-scored runs are additional.
Demo 18 takes 5-7 minutes to present or 60-90 minutes as a local identity and
test-design workshop. Cloud setup, administrator approval and package downloads
are additional.
Demo 19 takes about five minutes to present or 45-60 minutes as an issue,
identity and recovery workshop. Credential setup and cloud-agent latency are
additional; an offline preview is not a live task.
The optional enterprise-design track adds 20-30 minutes offline and needs no
GitHub organization, credentials or cloud provisioning.

The deeper workshop tracks take longer: plan **5-6 hours** for all foundation
labs, split across sessions, with setup and cloud queues additional. Individual
workshop times are estimates, not measured generation-speed claims.

> **Layout note:** if you clone all the demos as subfolders of this repo, they
> stay independent git repos. `.gitignore` excludes every `ghcp-demo-*/` folder
> so the index repo only ever tracks its own top-level files.

## Audience

These are **developer enablement** demos. They favour clarity and
repeatability over flash — every step has an expected outcome you can
verify on your own machine.

Demo 00 is built for **business analysts, product owners and operations leads**,
and deliberately requires no toolchain. Demo 15 is for **enterprise billing
operators and facilitators**, not coding participants. Demo 16 is for platform,
security, and developer-experience engineers designing agent automation. Demo
17 is for plugin, skill, MCP, and custom-agent authors who need regression
evidence rather than anecdotal chat results.
Demo 18 is for platform engineers, identity/security architects and developers
building governed headless agents.
Demo 19 is for developers and platform engineers proving the smallest
issue-to-cloud-agent interaction before building broader migration automation.

## Prerequisites (by demo)

| Demo | Needs |
|------|-------|
| 00    | Browser for replay; PowerShell for the runner. Copilot/network only for live authoring. |
| 01    | Copilot-enabled editor, browser, and Python 3 or another trusted HTTP server for JavaScript module imports. |
| 02    | VS Code Chat, Python 3.10+, an isolated environment, and the declared pytest dependency. |
| 03    | VS Code Chat, Node 20+, npm, and the declared TypeScript/Express 4/Vitest dependencies. |
| 04    | [Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli), Python, and Git; `gh` only for the optional GitHub exercise. |
| 05    | Supported Chat surface, Python 3.10+, and declared dependencies. Prompt-file support differs between extension-host and Agent Host sessions. |
| 06    | An eligible paid Copilot plan and allowed cloud-agent/review policies; an authorized repo/fork. Python 3.11+ and Node 20+ for local work. See the starter gaps before running. |
| 07    | Python/development requirements for offline domain tests. Azure subscription, model access, `az`, `azd`, compatible extensions, and budget for the cloud track. |
| 08    | Browser to read; network only to refresh sources. No Azure deployment. |
| 09    | Repo access. Node 18+ and PowerShell for raw replay; Python for HTTP preview. Copilot for agent-driven replay; authorized Figma client/account/file access and plan/seat allowance for live calls. |
| 10    | Browser for replay; PowerShell for the runner. Node, declared `playwright-core`, and Edge for fresh automation. |
| 11    | Python 3.10+ and the package's `dev` extra for tests. No Excel installation or database connector. Use a sample-only clone. |
| 12    | Docker Desktop for the container build, or GnuCOBOL + GCC for a native Linux run. |
| 13    | Node 20.11+ for the original port/harness. Optional Java 25 and .NET 10 SDKs for the new targets. The multi-language Docker/devcontainer includes all three plus GnuCOBOL. No application packages. |
| 14    | Private repo access and Python 3.11+; PowerShell 7+ for the runner and a browser for local reports. No network, Jenkins, Docker, Maven, or model for offline triage. Optional read-only Copilot requires permitted provider access and explicit synthetic-data consent. |
| 15    | Browser; enterprise-owner/billing-manager billing access and authorised team administrator; licensed non-production-critical test accounts, approved spend/activity ceiling, recipients, baseline evidence, and rollback owner. Optional PowerShell 7 + `gh` for documented API checks. UI/read-only comparison if safe live access is unavailable. |
| 16    | Python 3.11+ and PowerShell 7+ offline. Live: disposable target, organization-owned GitHub App, protected environment, exact allow-list, approved managed user with Copilot access, and a bounded AI-credit/Actions budget. |
| 17    | Python 3.11+, PowerShell 7+, and Agency CLI 2026.9.16.4+ for plugin checks and task generation. Install the pinned MCP Python SDK. Docker plus MSBench, or Vally for trusted local content, is required only for model-scored runs. |
| 18    | PowerShell 7.4+ and .NET SDK 10.0.401 or a compatible servicing patch for local checks; Copilot CLI only for optional authoring. Infrastructure gate: Azure CLI/Bicep and Checkov 3.3.19. Live: isolated Azure subscription resources, authorised Entra administrator grants, GitHub App approval, private bootstrap access and budget; no cloud credentials needed locally. |
| 19    | Python 3.11+ (including its standard-library SQLite) and optional PowerShell 7+ for preview/enterprise rehearsal; no packages or network. Live: personal synthetic repo, eligible Copilot user, GitHub CLI, main-only secret environment, short-lived repository-scoped user token, explicit one-task consent and Actions/AI-credit budget. |
| 20    | Python 3.11+ (standard library only), PowerShell 7+ for `go.ps1`, and a browser for `docs\demo-console.html`. Optional read-only `-Live` check requires `gh` and enterprise metrics permission. |
| 22    | Python 3.11+ and PowerShell 7+ offline (standard library only); browser for the release page and control tower. Live: `gh` with an OAuth login (`gh agent-task` rejects a `GH_TOKEN` PAT), `gh aw` v1.2+, Copilot cloud agent, AI credits and Actions minutes, GitHub Pages and a `github-pages` environment reviewer. Org-billed Agentic Workflows, Automations and required reviewers on private repos need an organisation (Enterprise for private environments). GitHub only; no other cloud. |
| 21    | Windows 10/11 (the legacy half is .NET Framework 4.8), .NET SDK 10, PowerShell 7+, Git and VS Code. Optional Python 3 for the golden-master reproducibility check. `go.ps1 -Check` needs NuGet access once. The live agent run needs the GitHub Copilot upgrade extension (`ms-dotnettools.upgrade-agent`) and a Copilot plan; that run is a UI step and is not machine-verified. |

Access and service guidance was reviewed **7 September 2026** against
[GitHub cloud-agent documentation](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent),
[code review](https://docs.github.com/en/copilot/concepts/agents/code-review), and
[Figma rate limits/access](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/).
Quotas, previews, and organization policies can change independently of the code.
Demo 15's billing sources were checked **14 September 2026**, using REST API
**2026-03-10**; see its [feature-validation note and references](demo-15-cost-centre-ai-credits.md).
Demo 16's App and Copilot authentication sources were checked
**15 September 2026**; the Agent Tasks API remains public preview.
Demo 17's Agency CLI behavior and MCP protocol path were checked
**22 September 2026** against Agency **2026.9.16.4** and MCP Python SDK
**1.30.0**. Agency `eval-new` remains experimental.
Demo 18's Entra/GitHub/Azure sources were retrieved **29 September 2026**;
Copilot CLI help was inspected at **1.0.90-1**. Its build guide separates recorded
original evidence, fresh checks and outstanding live verification.
Demo 19's issue-assignment, Actions trigger and environment sources were checked
**1 October 2026**, with GitHub CLI **2.93.0** and REST API **2026-03-10**.
Its README and dated evidence separate the implemented trigger from actual live
assignment, agent execution and independent migration acceptance.
Demo 21's Microsoft Learn, Marketplace, VS Code and ATO sources were read on
**26 October 2026**, against the `ms-dotnettools.upgrade-agent` extension **1.1.718**.
The video it rebuilds predates the deprecation of the Modernize .NET agent in favour
of GitHub Copilot upgrade; its README separates machine-verified checks, the
prebaked .NET 10 reference and the UI steps that nobody here has machine-verified.
The Demo 15 source review is documentation validation, not a live check of
GB18030-Action. Demo 22's cloud agent, Automations, MCP, Agentic Workflows, Memory, environments and audit sources were
retrieved **7–8 December 2026** with GitHub CLI **2.103.3** and gh aw **1.2.2**; its verification log records
the concept-to-tasks workflow, prototyper and implementer sessions using the MCP context tools, the
seeded-PR block, a reviewer-gated Pages deployment and audit events joined by `agent_session_id`. AI Credit usage can incur real charges; do not lower production
defaults or consume credits merely to demonstrate a threshold.

## The setup these demos were built with

Demos 04, 05, 07 and 09 explore a customised Copilot install. This is the shape
of the environment they were authored and tested against — useful as a
reference for what "configured Copilot" actually looks like in practice.

The original examples used **GitHub Copilot CLI 1.0.79** on Windows 11 /
PowerShell 7. The documentation refresh inspected **1.0.84-1** on
**7 September 2026**. These are recorded versions, not a requirement that every
demo use an identical global installation.

**MCP servers** (`~/.copilot/mcp-config.json`) — extend the agent with tools
beyond the filesystem and shell:

| Server | Transport | Why |
|--------|-----------|-----|
| [`context7`](https://github.com/upstash/context7) | local (`node`) | Current, version-accurate docs for third-party libraries and frameworks |
| [`microsoft-learn`](https://learn.microsoft.com/api/mcp) | http | First-party Microsoft / Azure / .NET docs + official code samples — the sourcing backbone for demos 07 and 08 |
| [`figma`](https://mcp.figma.com/mcp) | http | Design context, variables and screenshots for demo 09 |
| `figma-demo` | local (`node`) | Offline replay of captured Figma responses, so demo 09 can be run without burning Figma quota |

Register one with `copilot mcp add`, or `/mcp` inside the CLI. Enterprise
environments will usually add internal servers on top of these — those are
omitted here.

**Custom agents** (`~/.copilot/agents/*.agent.md`) — narrow, single-purpose
subagents that run in their own context window, layered on top of the CLI's
built-ins (`explore`, `task`, `general-purpose`, `code-review`,
`security-review`, `research`, `rubber-duck`):

- `explore` — fast read-only codebase Q&A
- `task` — runs verbose builds/tests/lints, returns the signal not the noise
- `rubber-duck` — second opinion from a *different* model family, to break
  single-model blind spots
- `python-reviewer` — house Python conventions

Project-scoped agents live in `.github/agents/` and travel with the repo.
Agent names and availability depend on the host and configuration; inspect
`/agent` and `/env` rather than assuming every listed custom agent is built in.

**Skills** (`~/.copilot/skills/`) — reusable procedural playbooks the agent
loads on demand: document generation (`docx`, `pptx`, `xlsx`), design and
front-end work (`canvas-design`, `frontend-design`, `figma-design-to-code`,
`web-design-reviewer`, `ui-screenshots`, `theme-factory`), and workflow helpers
(`code-checklist`, `loop`, `web-artifacts-builder`). Skill packs can also be
installed from plugin marketplaces — the Azure pack (`azure-deploy`,
`azure-diagnostics`, `azure-kubernetes`, `azure-cost`, and ~30 more) is what
demo 07 leans on.

**Instruction layering** — this is the single highest-leverage customisation,
and the subject of demo 05. These are different scopes of context, not a
universal override chain:

```
~/.copilot/copilot-instructions.md          personal CLI defaults
<repo>/.github/copilot-instructions.md      repository conventions
<repo>/AGENTS.md                           repository agent contract
<repo>/.github/instructions/*.instructions.md  matched file/task guidance
<subdir>/AGENTS.md                         nested guidance where supported
```

Applicable instructions are combined; avoid conflicting rules and inspect
what actually loaded. VS Code does not use custom instruction files for
inline suggestions. Nested discovery and prompt-file behavior vary by host.
See [current VS Code guidance](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

**Canvases** — interactive side panels (kanban boards, whiteboards, data-flow
diagrams) for work that's easier to see than to describe in chat.

## Pushing these to GitHub

This is not a monorepo: each standalone demo (00–14 and 16–19) has its own Git history,
remote, and working tree. Demo 15 is committed with the index, not added as a
new repository in `repos.txt`. Committing the index does not commit any ignored child repository.
Inspect and commit each intended change separately before publishing.

The scripts below are **publishing tools**, not setup or validation commands.
They can create repositories and push `main`; unmarked entries are public by default.
Review the authenticated account, target list, visibility, and staged content
first, especially for private demos 09 and 14.

```powershell
# Windows / PowerShell
.\push-all.ps1
```

```bash
# macOS / Linux
./push-all.sh
```

The scripts read `repos.txt` (`name|description[|public or private]`), create
missing repos under the authenticated `gh` user, and push `main`.
An explicit `|private` always creates privately and refuses a non-private
existing target. Repository visibility is checked before content is pushed,
and the actual origin push URL must match that checked target. A failed
metadata request stops publication rather than being treated as a missing repo.
They do not commit new edits in already-initialized
repos, and they do not configure issue/wiki settings or establish branch
protection. `-Private` (PowerShell) or `--private` (Bash) requests private
creation, including for otherwise public entries. Explicit `|private` always
wins over public defaults; existing visibility is never changed.
Do not remove private markers merely to get a publishing command to succeed.

## License

The index is MIT licensed; see `LICENSE`. Check each demo's license and any
separate rights/permissions for incorporated design assets before redistribution.
