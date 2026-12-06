# forgeguard – design

Status: draft – awaiting the author's approval · Date: 5 Dec 2026 · Author: Ahmed Amine Zouaoui (MrWillingten), drafted with Claude

## 1. Intent

forgeguard is a **secure software factory that runs on one laptop**: a private Git forge with CI,
an image registry, a Kubernetes cluster deployed by GitOps, and monitoring. It is **built entirely
from code with one command** and then **attacked by scripted supply-chain attacks** whose results
prove, with evidence, which defences hold.

Why it exists:

- **Learning by building.** The author is a 1st-year cybersecurity engineering student. The project
  is the vehicle to learn DevOps/DevSecOps to an intermediate level: CI/CD, infrastructure as code,
  containers, Kubernetes, GitOps, supply-chain security, policy as code and observability.
- **Portfolio.** A public GitHub project with the same rigour as the author's earlier hotel project
  (ADRs, threat model, tests, CI, changelog, releases) that can be demonstrated live in 5 minutes.
- **Explainability.** Every component and line must be explainable by the author. Small, boring,
  well-known tools beat clever ones.

Why a factory and not a single tool: a gap check on 5 Dec 2026 found that the first candidate (an
open egress monitor for self-hosted CI runners) is already covered by an open-source tool
(CargoWall), and the runner-up ideas were weakened in the same way. A factory's value is the
integration, the proof and the explanations, which a new competitor cannot make obsolete
(research and gap check: `docs/research/`).

## 2. What the user gets (expected outputs)

1. **A CLI, `forgeguard`**, cross-platform (Windows 11 PowerShell first, Linux, macOS):

   | Command | Result |
   |---|---|
   | `forgeguard doctor` | checks prerequisites (Docker Desktop/Engine running, RAM, ports, tool versions) and explains any fix |
   | `forgeguard up` | builds the whole factory from nothing, idempotent; prints the URLs and the generated admin credentials location |
   | `forgeguard status` | health of every component |
   | `forgeguard attack [SCENARIO…]` | runs all or some attack scenarios |
   | `forgeguard report` | writes the evidence report (Markdown + JSON, HTML later) |
   | `forgeguard down` | removes everything forgeguard created; nothing left on the machine |

2. **Web consoles on localhost** (existing tools, configured by us): Forgejo (Git + CI), Argo CD
   (what is deployed and whether it matches Git), Grafana (pipeline and security-event dashboards).
3. **A sample application** (deliberately tiny) that flows through the whole pipeline:
   push → build → SBOM → vulnerability gate → sign + provenance → registry → GitOps → admission
   policy → running in Kubernetes.
4. **Attack scenarios with a pass/fail report.** Each scenario states the attack, the expected
   control, what was observed, the verdict and links to evidence (logs, policy reports, dashboards).
   The report exits non-zero if any scenario fails, so it can gate CI.
5. **Documentation:** architecture with diagrams, ADRs, threat model, scenario catalogue mapped to
   the threat model and to OWASP CI/CD Top 10, runbooks, user guide, and a short demo recording.

Showcase first: one sample app, everything tuned for the demo. Built cleanly enough that
"bring your own app" can be added later (non-goal for v1).

## 3. Goals, non-goals, anti-goals

**Goals (v1.0)**

- G1 Fresh clone → `forgeguard up` works on Windows 11 + Docker Desktop (WSL2) and on Linux.
- G2 `up` finishes in ≤ 15 min on the author's laptop after first download; the whole factory uses
  ≤ 8 GB RAM at idle (budget in §7).
- G3 Every security control claimed in the docs is proven by at least one attack scenario.
- G4 All v1 scenarios (§6) pass; each also has a documented "why it would succeed without the control".
- G5 `down` leaves no containers, networks, volumes or clusters behind.
- G6 The forgeguard repo itself is a model of what it preaches: CI on Windows + Linux, end-to-end
  run of the factory in CI, signed releases with SBOM and provenance, OpenSSF Scorecard ≥ 7.
- G7 The author can explain every component and line (Definition of Done, as in the hotel project).

**Non-goals (v1)**

- Production use, high availability, multiple users or teams, cloud deployment.
- Bring-your-own-app / template mode (planned later).
- Windows-native CI runners; macOS is best effort.
- Our own web UI: the existing consoles plus the report are the interface.
- Writing a novel security engine (egress firewall, scanner, admission controller): we integrate
  proven tools and prove them.

**Anti-goals (failure even if it "works")**

- Security theatre: a control described in the docs but not proven by a scenario.
- A tutorial clone (to-do app on Kubernetes) with nothing to say about security.
- Components the author cannot explain, or that need a paid account.
- A laptop that cannot do anything else while the factory runs.

## 4. Constraints

- Hardware: one laptop, Windows 11, 24 GB RAM. Docker Desktop with the WSL2 backend (free for
  personal/education use). All components run as Linux containers.
- Free only: no paid cloud, no paid licence. Internet is used to download images, charts and
  vulnerability data during `up`; the running factory is otherwise local.
- Solo author, 10–20 h/week, no fixed deadline; work stops at natural checkpoints for reflection.
- Languages: Python for the CLI, scenarios and report; Go introduced later for one small component.
- Public repository `MrWillingten/forgeguard`, Apache-2.0.

## 5. Approaches considered

| | A. Separate build side and run side (chosen) | B. Everything in one cluster | C. VMs + Ansible |
|---|---|---|---|
| Shape | Forgejo, runner, registry in Docker Compose; k3d cluster for Argo CD, Kyverno, monitoring, app; OpenTofu installs into the cluster | Forgejo, runner, registry, Argo CD… all as Kubernetes workloads via Helm | Hyper-V/VirtualBox VMs configured by Ansible |
| Security realism | CI separated from production by a network boundary – itself a lesson and a scenario | CI jobs building images in-cluster need privileged pods: a hole to defend | Realistic, classic |
| RAM | ~6–7 GB | ~8–10 GB | highest |
| Speed of up/down | minutes | minutes | 30+ min |
| Windows fit | good (Docker Desktop) | good | fiddly |
| Cost | two technologies (Compose + Kubernetes) | chicken-and-egg (Argo CD depends on Forgejo in the same cluster) | slow, dated for container work |

The author chose **A** (5 Dec 2026). C is dropped; B's in-cluster forge could be a later experiment.

## 6. Architecture

### 6.1 Components

**Build side – Docker Compose project `forgeguard-build`**

| Component | Tool | Role |
|---|---|---|
| Forge | Forgejo | Git hosting, Forgejo Actions (GitHub-Actions-compatible CI), secrets, two repos: `sample-app` (code) and `deploy` (GitOps manifests) |
| Runner | Forgejo runner | Picks up CI jobs; launches job containers on a dedicated Docker daemon, never on the host's |
| Job daemon | Docker-in-Docker (`ci-docker`) | The only daemon jobs can use; lives on the contained network (6.2). Privileged – recorded as an accepted risk in the threat model |
| Registry | Zot | OCI registry; stores images, signatures, SBOMs and attestations (OCI referrers) |
| Egress proxy | Squid (or equivalent) with an allowlist | The only path from CI jobs to the internet; logs every allowed and denied request |
| Simulated internet | `attacker` container (`exfil.attacker.test`) | Stands in for an attacker's server so exfiltration can be tested locally and safely |

**Run side – k3d cluster `forgeguard`** (k3s in Docker; ships a NetworkPolicy controller)

| Component | Tool | Role |
|---|---|---|
| GitOps | Argo CD | Syncs the `deploy` repo from Forgejo into the cluster; manages the platform add-ons after bootstrap (app of apps) |
| Admission policy | Kyverno | Verifies image signatures and provenance, allows only the local registry, enforces pod security (non-root, no privilege, limits) |
| Metrics | Prometheus | Metrics from Argo CD, Kyverno, the app, and the build side |
| Logs | Loki (single binary) + Alloy | Collects cluster logs and the egress-proxy and runner logs |
| Dashboards | Grafana | Pipeline, security events, scenario evidence |
| App | `sample-app` | Tiny Python web service with one real dependency, distroless/non-root image |

**Pipeline tools inside CI jobs:** Syft (SBOM), Grype (vulnerability gate), cosign (signing and
attestations), gitleaks (secret scanning), hadolint (Dockerfile lint).

**CLI – `forgeguard` (Python)** orchestrates: Docker Compose, k3d, OpenTofu, Forgejo API, the
scenarios and the report. It shells out to the official tools rather than reimplementing them.

### 6.2 Networks and trust boundaries

```
             real internet (downloads during `up`; allowlisted hosts only for CI jobs)
                     │
   ┌─────────────────┼──────────────── net: egress (has a gateway) ──────────────┐
   │           [egress-proxy]                                     [attacker]      │
   └─────────────────┼──────────────────────────────────────────────────────────────┘
                     │
   ┌─────────────────┼──────────── net: ci-jobs (internal: no gateway) ───────────┐
   │   [ci-docker → job containers]   [runner]   [forgejo]   [zot]               │
   └──────────────────────────────────────────────┼───────────┼─────────────────┘
                                                  │           │
   ┌──────────────────────────── net: delivery (internal) ────┼─────────────────┐
   │                                   [forgejo]           [zot]   [k3d nodes]   │
   └────────────────────────────────────────────────────────────────────────────┘
```

- **Containment by topology, not by settings.** Jobs sit on an `internal` Docker network with no
  route out. The proxy is the only member that also sits on a network with a gateway. Setting
  `HTTP_PROXY` is a convenience; ignoring it does not open a path, because there is none. DNS for
  external names is not resolvable from `ci-jobs`, which also closes DNS tunnelling.
- **CI cannot reach the cluster.** The k3d nodes are not on `ci-jobs`. Delivery happens only
  through Git (`deploy` repo) and the registry: CI pushes, Argo CD and the kubelet pull.
- **In-cluster egress** is restricted with NetworkPolicies (default deny for the app namespace).
- Trust boundaries for the threat model: developer → forge; forge → runner/jobs; jobs → internet
  (via proxy); jobs → registry; registry/forge → cluster; cluster → workloads.

Exact wiring (which networks k3d nodes join, how Argo CD resolves `forgejo`) is verified in the
first spike (§9, risk R1).

### 6.2.1 What CI jobs may reach (decided by the author, 5 Dec 2026)

**Narrow allowlist, honest limit.** The proxy allows only what builds truly need: the Python
package index (`pypi.org`, `files.pythonhosted.org`) and the few image hosts the base images come
from. Everything else jobs use is brought in during `up`: the CI actions are mirrored into Forgejo,
and the pipeline tool images (Syft, Grype, cosign, gitleaks, hadolint) and the vulnerability
database are copied into Zot or a cache volume. `github.com` is **not** on the list.

Stated limit (README, threat model, and every S1–S3 report entry): exfiltration *through an allowed
host* (for example publishing a package to PyPI with the attacker's own account) remains possible
in v1. Closing it with local package mirrors (fully offline CI) is a "Later" item.

### 6.2.2 Where the admission rules apply (decided by the author, 5 Dec 2026)

**App namespace only.** "Only images from our registry" and "only images signed by our key" are
enforced in the app namespace (`apps`). Pod-security rules (non-root, no privilege, limits) are also
enforced there. Platform namespaces (Argo CD, Kyverno, monitoring) are exempt, because their images
come from public registries unsigned by us; the docs and the report say so. Extending the rules to
the platform (mirror + sign platform images) is a "Later" item.

### 6.2.3 How evidence crosses the build/run boundary (Claude's call)

Only the **run side pulls**; nothing on `ci-jobs` can reach the cluster. The proxy and runner write
their logs to named volumes. A small Alloy instance on the build side, attached to `delivery` only
(not `ci-jobs`), reads those volumes (no Docker socket mounted) and pushes to Loki through a port
the cluster exposes on `delivery`. Prometheus in the cluster scrapes build-side metrics endpoints
over `delivery`. S4 also checks that a job cannot reach that Loki port.

### 6.3 Main flows

1. **`up`:** doctor checks → generate local secrets (admin passwords, cosign key pair, runner
   token) into a git-ignored state folder → `docker compose up` build side → configure Forgejo
   (admin, org, repos, secrets, runner registration) through its API or OpenTofu → create the k3d
   cluster from a declarative k3d config → OpenTofu installs Argo CD (Helm) → Argo CD installs
   Kyverno, monitoring and the app from the `deploy` repo → seed `sample-app` and `deploy` repos
   from `seed/` → wait until healthy → print URLs.
2. **Delivery:** push to `sample-app` → CI: lint, gitleaks, tests, build image, Syft SBOM, Grype
   gate (fail on critical with a fix available), push to Zot, cosign sign + attest SBOM and
   provenance → CI commits the new image **digest** to `deploy` → Argo CD syncs → Kyverno verifies
   signature, attestation, registry and pod security → pod runs.
3. **`attack`:** each scenario prepares its malicious input (a commit, a workflow, a manifest, a
   pushed image), triggers the pipeline or the cluster, waits for the outcome, collects evidence,
   cleans up, and records a verdict.
4. **`down`:** delete cluster, compose project, volumes, networks and the state folder (with a
   confirmation, `--keep-state` to keep generated secrets). **Download caches survive** `down`:
   pulled images, the vulnerability database and the downloaded tool binaries, all in places
   `forgeguard status` lists. `down --purge` removes those too. G5 is tested against this rule:
   after `down`, only the listed caches remain; after `down --purge`, nothing does.

### 6.3.1 How the CLI runs and gets its tools (Claude's call)

The CLI runs **natively** in Windows PowerShell, and in a shell on Linux/macOS; WSL is used only
by Docker Desktop underneath. The user installs only Docker Desktop (or Docker Engine) and Python.
`forgeguard tools install` downloads **pinned versions** of k3d, kubectl, helm and OpenTofu into a
forgeguard tools folder and **verifies their SHA-256 checksums** against values committed in the
repo (a supply-chain project should not run unverified binaries). `doctor` checks both. CI tests
the CLI on Windows and Linux.

### 6.4 Attack scenarios (v1 catalogue)

| ID | Attack | Expected control | Evidence |
|---|---|---|---|
| S1 | Poisoned dependency in a CI job sends the CI secrets to `exfil.attacker.test` over HTTPS | No route out; proxy denies non-allowlisted host | Proxy deny log; attacker received nothing |
| S2 | Same, by connecting directly to the attacker's IP, ignoring the proxy | Internal network has no gateway | Connection failure in job log; attacker received nothing |
| S3 | Exfiltration through DNS queries | External DNS not resolvable from `ci-jobs` | Job log; attacker DNS log empty |
| S4 | Compromised CI job tries to reach the Kubernetes API | CI and cluster on separate networks | Job log |
| S5 | Deploy an unsigned image | Kyverno signature check rejects | Argo CD sync error + Kyverno policy report |
| S6 | Deploy an image signed with the wrong key, or swap a signed tag to another digest | Signature bound to key and digest | Kyverno rejection |
| S7 | Deploy an image from a public registry (e.g. Docker Hub) into `apps` | Registry allowlist policy | Kyverno rejection |
| S8 | Deploy a pod running as root / privileged | Pod-security policies | Kyverno rejection |
| S9 | Add a dependency with a known critical vulnerability | Grype gate fails, nothing pushed | CI log; image absent from Zot |
| S10 | Commit a secret (fake cloud key) | gitleaks fails the pipeline | CI log |
| S11 | Compromised app pod tries to reach the internet | NetworkPolicy default deny | Connection failure; policy listed |

Every scenario carries: threat-model reference, OWASP CI/CD Top 10 / ATT&CK mapping, why it would
succeed without the control, and cleanup. Scenarios are data plus small Python steps, so new ones
are cheap to add. A `--without-controls` mode that shows S1/S5 succeeding when the control is off
is a stretch goal (it is the strongest demo, but must never be the default).

### 6.5 Report

`forgeguard report` writes `reports/<timestamp>/report.md` and `report.json`: environment, tool
versions, per-scenario verdict, timings, evidence excerpts and links to Grafana. Exit code is non-zero
on any failure.

## 7. Resource budget (estimates to verify in the spike)

| Part | Idle RAM (estimate) |
|---|---|
| Forgejo + runner + dind + Zot + proxy + attacker | ~1.5 GB |
| k3d (1 server node) + Argo CD | ~1.5 GB |
| Kyverno | ~0.3 GB |
| Prometheus (short retention) + Loki + Alloy + Grafana | ~1.5–2 GB |
| sample-app | < 0.1 GB |
| **Total** | **~5–6 GB**, target ≤ 8 GB with headroom for builds |

Docker Desktop's WSL2 memory limit must allow ~10 GB; `doctor` checks and explains `.wslconfig`.

## 8. Quality bar for the forgeguard repository itself

Mirrors the hotel project's rules, adapted:

- Conventional Commits, one branch per story, PRs with `Closes #n`, squash-merge, milestones per
  phase, annotated tags and GitHub releases, CHANGELOG, ADRs (`docs/adr/`), `CLAUDE.md` with stable
  rules and living status.
- CI (GitHub Actions): ruff, mypy, pytest with coverage floor, bandit, gitleaks, actionlint/zizmor,
  hadolint, `tofu validate`, kubeconform; on Linux **and Windows** for the CLI; a separate job that
  runs `forgeguard up` + `attack` end to end on a Linux runner (nightly and on release).
- Releases: Python package, SBOM, signatures and provenance on GitHub; Scorecard badge.
- Every user-visible statement of a security property links to the scenario that proves it.

## 9. Milestones (each ends at a natural reflection point)

| # | Milestone | Done when |
|---|---|---|
| M0 | Foundations | Repo hygiene (licence, README, SECURITY, CONTRIBUTING, CLAUDE.md), CI skeleton, ADR 0001–0004, threat model v1, scenario catalogue reviewed |
| M1 | Spike → walking skeleton | Throwaway spike answers R1–R3; then `doctor`/`up`/`down` bring up Forgejo + runner + Zot + k3d + Argo CD, and an **unsigned** sample app deploys through GitOps |
| M2 | Supply chain | SBOM, vulnerability gate, signing, attestations, Kyverno verification; S5–S10 pass |
| M3 | CI containment | Network topology + proxy + attacker; S1–S4 pass |
| M4 | Evidence | Monitoring stack, dashboards, `report`, S11; e2e job in CI |
| M5 | v1.0 | Docs, demo recording, signed release, Scorecard ≥ 7, public announcement |
| Later | Ideas | Fully offline CI (local package mirrors), admission rules for platform namespaces, OpenBao for secrets, keyless signing (local Sigstore), Falco runtime detection, `--without-controls` demo, bring-your-own-app, a Go component (e.g. a small admission or report service), comparing the topology approach with CargoWall |

## 10. Risks

| # | Risk | Mitigation |
|---|---|---|
| R1 | Docker Desktop/WSL2 networking: k3d nodes reaching Forgejo and Zot by name; `internal` networks behaving as on Linux | Spike first (M1); fallback: put k3d on the `delivery` network via k3d's network option, use IPs |
| R2 | Forgejo Actions compatibility with common actions, and actions needing GitHub downloads through the proxy | Pin a small set of actions; mirror them into Forgejo; allowlist the minimum |
| R3 | Privileged dind is itself a risk | Isolated network, no host socket, documented accepted risk; later: rootless BuildKit |
| R4 | Vulnerability DB and chart downloads need internet | Done during `up`, cached in volumes; documented |
| R5 | RAM pressure on the laptop | Budget in §7, short retention, `doctor` check, optional profiles (monitoring off) |
| R6 | Scope creep / burnout | Milestones with reflection points; "Later" list; cut monitoring depth before cutting scenarios |
| R7 | Signing key handled by CI could sign malicious code if CI is compromised | Stated in the threat model; mitigated later by keyless signing tied to workflow identity |

## 11. Decided vs left to the builder

**Decided by the author:** factory direction; approach A; showcase first; public repo
`forgeguard`, `main` branch; Windows 11 dev laptop plus Linux support; no fixed calendar – work
starts now and pauses at natural reflection points (the hotel project's 14 Dec demo is the
author's to balance); narrow CI allowlist with the limit stated (§6.2.1); admission rules on the
app namespace only (§6.2.2).

**Claude's calls (author may correct):** the tool choices in §6.1 (Zot over Harbor for RAM; k3d
over kind for its built-in NetworkPolicy and registry support; Syft/Grype; Squid-style proxy;
Kyverno over OPA Gatekeeper for readability); containment by topology; the scenario list; the
milestone order; Apache-2.0; the CLI name `forgeguard`; download caches survive `down`
(§6.3); native CLI with pinned, checksum-verified tools (§6.3.1); evidence pulled across the
boundary, never pushed from `ci-jobs` (§6.2.3).

**Left to the builder (plan):** folder layout; CLI framework; whether Forgejo is configured through
its API from Python or an OpenTofu provider (decide after checking provider maturity); exact
versions; sample-app language details; dashboard content; which parts the author writes by hand
(each milestone should include some author-written code reviewed by Claude, for learning).
