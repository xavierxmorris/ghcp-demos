# Facilitator guide: teach the decision, not just the prompt

The suite contains **23 demos**, numbered 00–22: **22 independent repositories**
for 00–14 and 16–22, plus a documentation-only operator guide for 15 in this index.
Each standalone demo's README provides orientation and links to a deeper guide
(a `WORKSHOP.md`, or for demos 21 and 22 a `RUN-SHEET.md`).
Demo 15 contains its presenter track and operator lab in the same guide.
Use the short presenter track to show the idea; use the workshop to let
participants test it, make a bounded change, and explain the evidence.

The extra plugin-spec demo is not part of this listed sequence.

## Workshop catalog

Times are planning estimates after setup. Model latency, cloud queues, image
downloads, account provisioning, and billing-report/alert delays are additional.
Links for 00–14 and 16–19 point to standalone repositories; publishing this index does not
publish their guide files. Demo 15 is tracked and published with this index.

| Demo | Deeper guide | Suggested time | Participant deliverable |
| --- | --- | --- | --- |
| 00 | [Requirements to acceptance](https://github.com/xavierxmorris/ghcp-demo-00-design-to-clickthrough/blob/main/WORKSHOP.md) | 45-60 min | Manual acceptance matrix and v1.1 impact assessment |
| 01 | [Explainable completions](https://github.com/xavierxmorris/ghcp-demo-01-hello-completions/blob/main/WORKSHOP.md) | 30 min | Input/output contract and a detected leap-year defect |
| 02 | [Root-cause debugging](https://github.com/xavierxmorris/ghcp-demo-02-python-quickfix/blob/main/WORKSHOP.md) | 45 min | Focused pricing repair and controlled promo-date tests |
| 03 | [Reviewable API slices](https://github.com/xavierxmorris/ghcp-demo-03-todo-api-ts/blob/main/WORKSHOP.md) | 60-75 min | Domain/HTTP contract, negative cases, and coherent build output |
| 04 | [Bounded terminal automation](https://github.com/xavierxmorris/ghcp-demo-04-copilot-cli-toolkit/blob/main/WORKSHOP.md) | 45-60 min | Dry-run byte checks and source-lined log analysis |
| 05 | [Testable instruction contracts](https://github.com/xavierxmorris/ghcp-demo-05-agents-md-customization/blob/main/WORKSHOP.md) | 60 min | Controlled comparison and Decimal boundary tests |
| 06 | [Delegation and review](https://github.com/xavierxmorris/ghcp-demo-06-coding-agent-and-review/blob/main/WORKSHOP.md) | 60-90 min | Agent-ready issue, acceptance matrix, reviewed revision |
| 07 | [Tools versus agent quality](https://github.com/xavierxmorris/ghcp-demo-07-foundry-hosted-agents/blob/main/WORKSHOP.md) | 60 min offline | Tool contract and correctly targeted evaluation plan |
| 08 | [Falsifiable research](https://github.com/xavierxmorris/ghcp-demo-08-foundry-control-plane-vs-foundry-local/blob/main/WORKSHOP.md) | 45 min | Claim ledger and architecture decision record |
| 09 | [Private: MCP and design evidence](https://github.com/xavierxmorris/ghcp-demo-09-figma-design-to-code/blob/main/WORKSHOP.md) (access required) | 45 min | Fixture provenance and design/accessibility scorecard |
| 10 | [Requirements versus assertions](https://github.com/xavierxmorris/ghcp-demo-10-ato-brd-to-clickthrough/blob/main/WORKSHOP.md) | 60 min | Independent arithmetic and a classified failure report |
| 11 | [Reconciliation semantics](https://github.com/xavierxmorris/ghcp-demo-11-excel-merge-agent/blob/main/WORKSHOP.md) | 60 min | Approved field/rule decisions and observed run evidence |
| 12 | [The maintained ABI boundary](https://github.com/xavierxmorris/ghcp-demo-12-cobol-c-interop/blob/main/WORKSHOP.md) | 60 min | Field-level ABI explanation and two-path build evidence |
| 13 | [Characterization and remediation](https://github.com/xavierxmorris/ghcp-demo-13-modernize-legacy-cobol-app/blob/main/WORKSHOP.md) | 75 min | Legacy observation, modern outcome, and sign-off rationale |
| 14 | [Private: Jenkins pattern decisions](https://github.com/xavierxmorris/ghcp-demo-14-jenkins-to-github-actions-hackathon/blob/main/WORKSHOP.md) (access required) | 90 min lab / 3 build days | Source-linked triage, inactive reusable-workflow drafts, policy refusal, and human decisions |
| 15 | [Cost centres and AI Credit budgets](demo-15-cost-centre-ai-credits.md) | 10–15 min presenter / 45–60 min operator lab | Cohort/UUID mapping, shared versus inherited limits, effective-budget explanation, redacted evidence, and rollback |
| 16 | [App-to-agent migration orchestration](https://github.com/xavierxmorris/ghcp-demo-16-copilot-agent-migration-orchestrator/blob/main/WORKSHOP.md) | 60–75 min | Identity-boundary explanation, deterministic routing, idempotency test, and production service-gap design |
| 17 | [Agency plugin evaluations](https://github.com/xavierxmorris/ghcp-demo-17-agency-plugin-evals/blob/main/WORKSHOP.md) | 60 min | Eval-shape decision, answer-key isolation, negative coverage, materialized tasks, and an honest regression-evidence plan |
| 18 | [Building the identity boundary](https://github.com/xavierxmorris/ghcp-demo-18-entra-github-agent-identity/blob/main/WORKSHOP.md) | 60-90 min | Architecture rationale, fresh local evidence, a bounded negative test and a least-privilege administrator handoff |
| 19 | [Issue to cloud agent and enterprise design](https://github.com/xavierxmorris/ghcp-demo-19-issue-to-cloud-agent/blob/main/WORKSHOP.md) | 45-60 min; optional 20-30 min enterprise track | Observed work-order/task evidence plus offline admission, trust-lane rationale, durable replay and negative cases |
| 20 | [Enterprise governance, usage, and security](https://github.com/xavierxmorris/ghcp-demo-20-copilot-governance-usage-security/blob/main/WORKSHOP.md) | 30 min presenter / 60 min lab | Multi-org policy resolution, 28-day cohort & DAU reconciliation, two-rule budget evaluation, and content-exclusion boundary design |
| 21 | [Agent upgrade, then prove it (run sheet)](https://github.com/xavierxmorris/ghcp-demo-21-modernize-dotnet-tax-app/blob/main/RUN-SHEET.md) | 30 min presenter; 60–90 min with a live agent run | A rehearsed upgrade run, a `-Compare` verdict, and a classification of any failing contract check as regression or deliberate change |
| 22 | [Agentic SDLC on GitHub (run sheet)](https://github.com/xavierxmorris/ghcp-demo-22-agentic-sdlc-control-tower/blob/main/RUN-SHEET.md) | 40 min presenter + 5 min buffer; ≈45 min pre-flight the day before | Identity at each hop, a live hand-off from a local branch to an org-level cloud agent whose session log shows MCP context calls, the three MCP config locations, a blocked seeded PR, a reviewer-approved deployment, a scheduled orchestrator's ticket comment, and one run's data view |

## Choose a session

| Session | Suggested selection | Keep outside the session |
| --- | --- | --- |
| Business and testing, 90 minutes | Selected acceptance exercises from 00 and 10 | Live app generation and toolchain installation |
| Developer foundations, two half-days | 01-03, then 04-06 | Unbounded refactors and real organization housekeeping |
| AI systems and evidence, half-day | Offline 07, research 08, authorized replay 09 | Azure provisioning and live Figma access unless prepared |
| Modernization, half-day plus setup | 11-13 | Real exports, production databases, and changing legacy evidence |
| CI modernization hack, three build days | 14 | Repository migration, production CI, estate-wide conversion and unapproved data/model access |
| Enterprise cost governance, 45–60 minutes | 15; operator-led, with read-only comparison fallback | Production-default changes, deliberate threshold/pool exhaustion, and waiting for delayed reports/alerts |
| Agent migration orchestration, 60–75 minutes | 16 | Production credentials, automatic merge, customer pipelines, and pretending a repository workflow is an organization webhook service |
| Plugin quality and evals, 60 minutes | 17 | Real customer incidents, production runbooks, untrusted Vally tasks, and claims based only on generated task files |
| Governed agent identity, 60-90 minutes | 18 | Live provisioning, customer data, credential exports, production permissions and any attempt to bypass admin consent |
| Issue-trigger proof, 45-60 minutes | 19 | Broad user-token exports, enterprise source, automatic merge, complex conversion and repeated paid tasks |
| Agent-driven framework upgrade, 30 min to 90 min | 21 | Bypass Approvals outside the disposable workspace, presenting the prebaked reference as agent output, and any claim the repository did not run |
| Agentic SDLC on GitHub, 40–45 minutes | 22 | Real customer data, automatic merge or deployment, unbudgeted fan-out of paid sessions, and claiming per-user permission trimming through a shared agent credential |

Do not compress all twenty into a single "hands-on" session. A room can watch
many demos; participants need time to inspect and challenge a smaller number.

## Before participants arrive

1. Confirm the audience, intended outcome, repository access, and available time.
2. Open each demo as its own workspace. Do not use the entire user profile or
   the index folder as the context for an individual coding exercise. Demo 15
   is the exception: read its guide here; the operator works in the enterprise UI.
3. Record Git revision, runtime/editor/CLI versions, selected model, and any
   nondefault instructions, agents, skills, or MCP servers.
4. Prepare a dedicated clone and synthetic fixtures. Preserve existing work.
5. Run the appropriate baseline and record expected failures or skips.
6. Pre-authorize accounts and budgets separately from code/tool permissions.
7. Keep an honest fallback: shipped pages, captured evidence, or local analysis.
   A replay is not a live run.

Use the README's prerequisites, not a blanket "any Copilot seat and no setup."
Cloud-agent policy, code-review policy, Figma access, and Azure permissions are
separate gates.

For demo 15, separately confirm enterprise-owner or billing-manager billing
access, an authorised team administrator, appropriate Copilot licences for
non-production-critical test users, and the enterprise's current UI/API support.
Prepare before-state teams, cost centres, budgets, policies, and usage evidence.
Check collisions, stale resources, direct assignments, and every potentially
overlapping budget. Agree the maximum real spend, bounded task count, alert
recipients, stop conditions, and rollback owners. A billing role alone does not
prove permission to create enterprise teams.

**Billing safety:** AI Credits are real consumption; an alert-only budget does
not enforce a spend ceiling and reporting can lag. Do not lower or replace a
production universal budget, exhaust a pool, or deliberately block developer
work. Use ordinary authorised test-user Copilot activity only, never stafftools,
charge generators, private endpoints, or synthetic production billing emission.
If safe isolation/headroom is unverified, use comparison-only mode. Preserve
evidence, stop activity, restore only demo changes, and use GitHub Support for
unexplained attribution/enforcement. Keep raw billing data and identity mappings
outside the public repository.

For demo 16, prepare a disposable repository and use offline mode unless the
organization-owned App, managed automation user, Copilot policy, exact target
allow-list, protected environment, and review owner are all ready. Run
discovery, issue creation, and assignment as separate observed steps. Do not use
an employee's long-lived token or imply that the repository workflow is the
production webhook service.

For demo 17, install the pinned MCP SDK and run the deterministic gate before
the session. If MSBench or Vally is not configured, teach task authoring and
materialization without claiming a model-scored result. Use only synthetic
fixtures, and use Vally only for content trusted to run as the invoking user.

For demo 18, run the local gate before the session and preserve the distinction
between the original build record and fresh results. Use the architecture and
Entra 403 as teaching material, not an excuse to broaden permissions. Live setup
requires separate cost approval, administrator grants and GitHub App consent;
the ordinary workshop does not provision Azure or open a real PR.

For demo 19, read the detailed README build walkthrough and prepare the personal
synthetic repository, owner consent, main-only environment and narrow expiring
user-token secret before enabling the issue trigger. Do not add a per-issue
environment approval to this selected automatic path; the resulting PR remains
the independent human-review boundary. Ordinary CI and the offline preview do
not start a model. Record the actual issue, run, session and PR separately.

The optional demo 19 enterprise track needs no live setup. Use `-Enterprise`
for nine synthetic requests and a real local SQLite ledger. First-run counts
are 2 admitted locally, 1 duplicate, 2 manual, 3 blocked and 1 deferred;
explicit replay adds no work. Explain why planned runner/network/credential
boundaries are not verified platform settings. Keep the ledger outside sealed
reports and use new output directories.

## Know the starting state

| Demo | Important baseline distinction |
| --- | --- |
| 00 | `-Check` checks assets; historical browser assertions are not rerun |
| 01 | Helpers are empty; serve JavaScript modules over HTTP |
| 02 | Two pricing failures are intentional; do not patch them before the learner exercise |
| 03 | Repository/router/server stubs and a build-root mismatch are learner work |
| 04 | No dry-run/argparse yet; transcript output is not the current CSV contract |
| 05 | One subtotal test passes while tax remains unimplemented |
| 06 | PATCH, browser-origin, frontend-test/lockfile, and historical review-workflow gaps are explicit starter work |
| 07 | Offline tests do not validate the model; saved eval configs are historical/nonportable |
| 08 | July feature matrix is dated; September refresh is scoped, not comprehensive |
| 09 | Raw replay is local; the full runner changes user configuration and output |
| 10 | Preflight can exit zero while reporting stale saved results |
| 11 | Current drift is semantically meaningful; `-Drift` restores clean samples afterward |
| 12 | Two build paths share a compiler and are not independent implementations |
| 13 | Node-only success is not fresh COBOL replay; compare remediation claims to scenario IDs |
| 14 | Python is deterministic; synthetic outcomes are not a customer conversion rate, and the default customer policy emits no drafts |
| 15 | Documentation-only; no runner or pre-created enterprise resources. Live enterprise state is unverified. ULB specificity differs from independent hard-budget headroom; future attribution/alerts can remain pending |
| 16 | Offline routing is real; live App/user credentials, organization policy, Copilot assignment, generated PR, and production webhook hosting remain separately configured |
| 17 | Nine authored tasks materialize successfully; public CI checks contracts and a real local MCP session, while model scores remain unrun until a supported Agency harness is configured |
| 18 | Hardened broker has 177 recorded tests; fresh local/hosted gates are reproducible. The original live setup is blocked at Entra admin grants; this clone contains no deployment state |
| 19 | Preview makes no API calls; enterprise mode reserves synthetic work locally and executes no lane; the separate live path creates the real issue/task/PR, never migration acceptance |
| 21 | `go.ps1 -Check` is the only machine claim. The Copilot upgrade agent, its confirmation questions, `assessment.md`/`plan.md`/`tasks.md`, Keep/Undo, the dashboard and F5 under the debugger are UI steps. `modern/` is a hand-built reference, not agent output; the legacy app runs through a dev-only in-process host, not IIS |
| 22 | `go.ps1 -Check` and CI prove the offline contracts. Teams, knowledge and fixture runs are synthetic; the knowledge graph is built from files in git; the control tower is a joined view, not a GitHub feature. Live agent sessions (including an org-level custom agent), Agentic Workflow runs (including the orchestrator), the seeded-PR block and the gated deployment were observed on 8 Dec 2026 in a private Enterprise Cloud org and must be re-run, not assumed. Repository MCP settings have no write API |

An expected failure is a teaching artifact. An environment failure is a setup
problem. An unexpected regression is a defect. Do not conflate them to improve
a pass count.

## There is no universal runner contract

Inspect the particular runner before executing it. Flag names are not consistent
enough to infer behavior across the suite.

| Runner | Important behavior |
| --- | --- |
| 00 `-Manual` / `-Live` | Presenter pacing / all-tools-allowed generation in the current clone |
| 10 `-Verify` / `--target` | Writes saved results and can bootstrap unspecified dependencies / alternate-target checks leave saved results unchanged |
| 11 `-Manual` / `-Drift` | Prints commands / generates, rejects, then restores synthetic fixtures |
| 12 `-Check` / `-Live` | Recreates build output / copied-workspace guardrail challenge |
| 13 `-Manual` / `-Live` | Prints commands / pauses through the verification story |
| 09 full runner/reset | User skill/MCP changes and an all-interface preview; reset deletes generated output, and `-Screenshot` overwrites a reference with an unpinned tool |
| 14 `-Manual` / `-Check` / `-Live` | Print-only commands / offline contracts / explicit-consent, read-only Copilot on shipped synthetic context; no migration or auto-merge |
| 15 no runner | UI-first operator lab; GET-only reporting examples and separately warned optional mutations, not automated billing setup |
| 16 `-Check` / normal run | Offline contracts / fresh synthetic fixture report; the live workflow is separately protected and manually dispatched |
| 17 `-Check` / normal run | Deterministic contracts plus Agency task generation / fresh scenario catalog report; neither mode runs a model-scored eval |
| 18 `-Check` / `-Verify` / `-Live` | File preflight / application and offline contracts / interactive Copilot authoring with a planning prompt, not deployment; no bypass flags added, but inherited CLI permissions still apply |
| 19 `-Check` / normal / `-Enterprise` / `-Live -AcceptLiveRun` | Offline contracts / request preview / local admission and lane-plan rehearsal / real unassigned issue creation, which can trigger paid cloud work after setup |
| 21 `-Check` / `-Run` / `-Reset` / `-Compare` / `-DriftDemo` / `-Live` | Full verification (about five minutes) / start the legacy or modern site / create a throwaway git workspace and open VS Code / judge an upgraded app by build, tests and HTTP contract / seed regressions into a scratch copy / guided run with pauses. No flag runs the Copilot agent for you |
| 22 `-Check` / `-Segment n` / `-Concept` / `-Prototype` / `-Build` / `-SeedPr` / `-Approve` / `-LiveTower` / `-ResetLive` | Offline contracts / one segment / concept issue that starts an Agentic Workflow / paid `prototyper` or `implementer` sessions / a real PR from a `demo/*` branch / approve the waiting Pages deployment / tower from GitHub APIs / close demo PRs and stale deploys. Offline segments never call GitHub |

Prefer normal interactive approval for new agent-driven work. A new folder,
source hash comparison, or an instruction saying "do not touch" is not a
security sandbox. Do not execute all-tools-allowed live modes in a valuable
working tree merely because they are convenient.

## Facilitate the learning loop

Ask participants to **predict**, **observe**, **explain**, **challenge**, and **recover**:

| Step | Facilitator prompt | Evidence |
| --- | --- | --- |
| Predict | What should happen, and which contract says so? | Independent expected result |
| Observe | What did the actual command or UI do? | Output, screenshot, or trace |
| Explain | Which code, rule, or source accounts for the result? | File/rule/case/source reference |
| Challenge | What deliberate error would this check detect? | Meaningful failing case |
| Recover | Did the bounded correction restore the contract? | Focused rerun and diff |

Avoid the "better prompt always produces better code" storyline. A model may
succeed without the extra instruction or fail with it. Measure what happened.
Do not require participants to stage a model failure to make the talk work.
For demo 15, challenge budget-precedence assumptions by comparing settings and
effective-budget evidence, not by creating a real outage. Recover means
restoring controls and membership; it does not undo charges or historical attribution.

## Evidence and acceptance rubric

| Level | What the participant can show |
| --- | --- |
| Demonstrated | Reproduces the supplied happy path and explains the tool used |
| Understood | Explains a negative/boundary case and cites the governing contract |
| Applied | Makes a bounded change with regression evidence and no unrelated edits |
| Evaluated | Identifies limitations, tests the test/oracle, and justifies a release decision |

Use this as a learning rubric, not a certification of production readiness.
Each participant's handoff should contain the revision, versions, input/context,
prompt, expected versus observed result, relevant diff, and unresolved limitations.
Include observed elapsed time only if it was actually measured.
For demo 15, substitute a non-sensitive activity purpose/ledger for prompt
contents, record shared/inherited/effective-budget evidence and alert delivery
status, and require rollback confirmation. Mark delayed attribution pending;
a comparison-only session is not a live enforcement test.

Do not put personal data, credentials, private designs, or customer telemetry
into a public evidence bundle. Retain private evidence only in approved storage.

## Version-sensitive claims to recheck

Documentation refresh date: **2026-09-07** for demos 00–14; demo 15's billing
sources were checked **14 September 2026**; demo 16's App and Agent Tasks
authentication sources were checked **15 September 2026**; demo 17's Agency
and MCP behavior was checked **22 September 2026**; demo 18's identity sources
were retrieved **29 September 2026**;
demo 19's issue-trigger, environment and assignment sources were checked
**1 October 2026**. These are rolling pages;
their retrieval date is not an invented product release date.

| Topic | Current source / boundary |
| --- | --- |
| CLI behavior | [CLI docs](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli); local help inspected at **1.0.84-1** |
| Instruction scope | [VS Code instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions); no inline-suggestion application or guaranteed combined order |
| Prompt files | [VS Code prompt files](https://code.visualstudio.com/docs/agent-customization/prompt-files); extension-host versus Agent Host distinction |
| Cloud agent / review | [Cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent) and [review](https://docs.github.com/en/copilot/concepts/agents/code-review); separate policies, optional approval preview |
| Hosted-agent costs | [Foundry hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents); active-session compute as well as model/evaluation use |
| Figma | [Access and limits](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/); plan, seat, client, and read-tool exemptions |
| COBOL | [GnuCOBOL](https://gnucobol.sourceforge.io/); stable **3.2**, released **2023-07-28**, distinct from the demos' 3.1.2 baseline |
| Enterprise AI Credit controls | [Demo 15 sources and boundaries](demo-15-cost-centre-ai-credits.md#references); REST **2026-03-10**, current UI labels/rollout must be rechecked; no live enterprise verification |
| App-to-agent authentication | [Demo 16 sources and setup](https://github.com/xavierxmorris/ghcp-demo-16-copilot-agent-migration-orchestrator#sources); installation tokens do not currently start Agent Tasks, and preview behavior must be rechecked |
| Agency plugin evals | [Demo 17 workshop](https://github.com/xavierxmorris/ghcp-demo-17-agency-plugin-evals/blob/main/WORKSHOP.md); checked with Agency **2026.9.16.4** and MCP Python SDK **1.30.0**; `eval-new` remains experimental |
| Entra/GitHub identity broker | [Demo 18 build guide](https://github.com/xavierxmorris/ghcp-demo-18-entra-github-agent-identity/blob/main/BUILD-GUIDE.md); .NET **10.0.401**, Copilot CLI help **1.0.90-1**, original live permission gate explicitly retained |
| Issue-opened cloud-agent proof | [Demo 19 source register](https://github.com/xavierxmorris/ghcp-demo-19-issue-to-cloud-agent/blob/main/docs/SOURCES.md); GitHub CLI **2.93.0**, REST **2026-03-10**, assignment and native-automation limits checked **1 October 2026** |

The refresh also observed Node **24.13.0**, Python **3.14.2**, and azd **1.28.0**.
That is not a claim that every demo was deployed or exercised on every one of
those versions. Individual guides separate local observations from historical
cloud/compiler evidence.

## Maintaining and publishing the suite

The index tracks its own files only. Child demo repos are ignored and keep their
own remotes and commits. Update a demo's README and workshop together; update
the catalog/prerequisites when a runnable contract changes.
Demo 15 is a top-level guide, so update it and both index catalogs together.
The suite has 20 demos but only 19 standalone demo repositories. Demo 15 remains
the reserved in-index guide; do not add a demo-15 repository entry to
`repos.txt` or create a separate repository.

`repos.txt` is a `name|description[|public or private]` publishing inventory,
not a dependency manifest. Legacy two-column entries retain their default
creation behavior. Explicit private entries are created privately and refused
if the remote is not private; the checked repository and origin push URL must match.
The publishing scripts can create repositories and push branches. They do not
commit new edits in existing repos, enable required reviews, or validate a demo.
Review visibility and account ownership explicitly, and retain demos 09 and 14's
privacy unless separately authorized to publish their contents. Keep private
source material and engagement context out of this public index.

For repeat sessions, use fresh exercise clones or preserve participant branches.
Stop only processes you started and remove only identified exercise outputs.
Do not reset an entire working tree or global Copilot configuration as cleanup.
