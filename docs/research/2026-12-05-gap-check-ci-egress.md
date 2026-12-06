# Gap check: open-source egress control for self-hosted CI runners

Date: 5 Dec 2026. Method: GitHub READMEs, issue and release pages read directly; web searches for
Forgejo/GitLab/Windows coverage. Not read: vendor docs sites (docs.bullfrogsec.com,
docs.codecargo.com), source code. Star counts are a snapshot.

## Competitors

| Tool | Licence | Mechanism | Self-hosted Linux | Non-GitHub CI | Windows | Maturity |
|---|---|---|---|---|---|---|
| StepSecurity Harden-Runner | Apache-2.0 action; self-hosted agent closed | runtime agent | Enterprise (paid) only | no | GitHub-hosted, audit only | 1.3k stars, company |
| CargoWall (CodeCargo) | Apache-2.0 (+ paid platform) | eBPF TC filters, DNS proxy, process attribution, OTLP export | **yes** (standalone binary) | **yes** (GitLab preset, Jenkins, Buildkite, "any Linux box") | no | 54 stars, v1.3.11 (24 Nov), v2.0.0-rc.18 (3 Dec), 17 open issues |
| BuildFence | MIT | TLS-decrypting proxy on the runner, policy generated from discovery run | beta | no | **explicitly no** | 0 stars, 7 commits, "young" |
| Buildcage | MIT | per-step network + proxy (Docker builds, single steps) | yes (Docker 25+) | no | no | 11 stars, active |
| Bullfrog | MIT (+ hosted control plane) | agent; root can bypass (README) | no | no | no | 132 stars, v0.11.1 (25 Aug) |
| Bolt (KoalaLab) | MIT | "transparent egress filtering" | contact vendor | no | no | 41 stars, v1.7.0 |
| bouheki | MIT / GPL-2.0 | eBPF + LSM, host level | n/a | n/a | no | **archived 21 Sep 2025** |
| runnerhq/runner | ? | per-job WFP enforcement on Windows | yes | GitHub only | **yes** (unverified) | new |
| GitHub native egress firewall | – | platform | no (GitHub-hosted Linux only) | – | no | technical preview |

## Verdict

- **Self-hosted Linux, any CI, open source: covered** by CargoWall (Apache-2.0, actively released,
  kernel-level). A student v1 would be a weaker copy. The report's claim "no open-source equivalent"
  is no longer true.
- **Forgejo/Gitea:** no tool names it, but CargoWall's standalone Linux binary should work on any
  Linux runner host — an integration (upstream contribution), not a new tool.
- **Windows runners:** the only real remaining gap (one new, unverified project). Needs the Windows
  Filtering Platform from Go or C; hard for a first project and demand evidence is thin.

## Knock-on checks for the runners-up

- **#2 VEX resolver:** weakened. `vexctl` (Apache-2.0, v0.4.4, Jun 2026) already merges VEX
  documents and filters SARIF results; Trivy discovers VEX through VEX Hub (`--vex repo`). What is
  left is narrower: verifying *who signed* a VEX document.
- **#3 attestation auditor:** registries now ship their own verifiers (`npm audit signatures`,
  `pypi-attestations`, `gh attestation verify`, `slsa-verifier`). A cross-registry view may still be
  open, but not checked in depth.

## Lesson

Single-purpose supply-chain security tools are a fast-moving niche: in 2026 a gap found in November
had several open competitors by December. "Be the only tool" is a fragile goal for a solo learner.
