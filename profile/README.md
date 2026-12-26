<p align="center">
  <img src="assets/warble-logo.png" alt="Warble Cloud" height="72">
</p>

<p align="center">
  <a href="https://warblecloud.ai"><img alt="warblecloud.ai" src="https://img.shields.io/badge/warblecloud.ai-Own%20the%20stack-0F8292"></a>
  <a href="https://playground.warblecloud.ai"><img alt="Playground" src="https://img.shields.io/badge/Playground-sample%20yard-10243A"></a>
  <a href="https://warblecloud.com"><img alt="Commercial" src="https://img.shields.io/badge/warblecloud.com-enquire-0B6572"></a>
  <a href="https://warbleoss.org"><img alt="OSS" src="https://img.shields.io/badge/OSS-warbleoss.org-C87900"></a>
</p>

<table>
<tr>
<td width="62%" valign="top">

# Own the stack. Ship the ops.

**Your cloud. Your telemetry. Intelligent operations.**

Deploy AI-native operations into infrastructure you control. Agents observe, reason, and propose. A named person approves before a write. AI proposes. Humans govern.

The public door is [warblecloud.ai](https://warblecloud.ai). The sample yard is [playground.warblecloud.ai](https://playground.warblecloud.ai). Commercial plans and Murmuration advisory stay on [warblecloud.com](https://warblecloud.com). This page does not list prices.

</td>
<td width="38%" valign="top">

```text
● warble-governance-gate                 illustrative
cluster.mode        BYOC (customer-owned)
mcp.access          read-only boundary
reflexion.state     shadow_mode (active)
policy.engine       OPA fail-closed
write.gate          requires named approver
```

Every investigative step stays read-only. Production writes stay behind policy evaluation and a named human sign-off.

</td>
</tr>
</table>

## AI Software Factory

Agentic operations, not just agentic development. Each row stays collapsed until you open it. The learning loop returns to the planner. It still stops at the approval gate.

<details>
<summary><code>● Intent(Human Intent — business goal, user story, incident…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

What a person wants: a business goal, a user story, or an incident. The factory starts here. It starts from a person.

</details>

<details>
<summary><code>● Plan(Reflexion Planner — context, architecture, tasks…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Reflexion-AI turns that intent into context, architecture, and tasks. A critic pass reasons and reviews. A critic pass does not write.

</details>

<details>
<summary><code>● Gate(Human Approval — governance and risk checks…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Governance gate. An agent can see a Kubernetes cluster and change nothing until a named person approves. Writes wait for that name.

</details>

<details>
<summary><code>● Build(Builder agents — code, tests, docs, IaC…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Builder agents draft code, tests, docs, and infrastructure changes. Ruffle MCP is the execution role, and only after the gate.

</details>

<details>
<summary><code>● Review(Critic agents — review, security, compliance…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Critic agents review for security and compliance. Scorecard-style and OSPS Baseline checks are an alignment target, not a certification.

</details>

<details>
<summary><code>● Observe(Heron Ops — cluster state, metrics, events, logs…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Heron Ops collects cluster state, metrics, events, and logs, and feeds runtime context for SBOM matching. The public repository is [fenward](https://github.com/warbletech/fenward) (formerly Heron Ops, and before that SteadyHelm). Default mode is read-only.

</details>

<details>
<summary><code>● Execute(Ruffle MCP — least privilege, approved changes…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

Ruffle MCP executes changes and remediation with controlled access. The public repositories are still [starling](https://github.com/warbletech/starling) and [starling-community](https://github.com/warbletech/starling-community). The operator formerly called Starling EX is Ruffle EX in public copy. Chart and module names stay `starling-ex`.

</details>

<details>
<summary><code>● Secure(ShrikeOps — risk, CVE, and misconfiguration…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

ShrikeOps finds risks, vulnerabilities, and drift. It consumes SBOMs and aligns with an LFX Security scanning view. Alignment with public standards is not a certification or a compliance claim. The public repositories are [thornward](https://github.com/warbletech/thornward) and [thornward-demo](https://github.com/warbletech/thornward-demo) (formerly ShrikeOps).

</details>

<details>
<summary><code>● Ship(CI/CD and production — build, scan, deploy…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

CI/CD builds, scans, and deploys. SBOM generation (SPDX, CycloneDX) belongs on this step. SLSA provenance and Sigstore signing are alignment targets for the pipeline, not a claim that a release is certified. Production stays in your environment, under your policies.

</details>

<details>
<summary><code>● Learn(Reflexion learning loop — improve plans, prevent recurrence…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

After production, observer agents read logs, metrics, and traces. The learning loop improves the next plan. It returns to the planner and still stops at the human gate.

</details>

**Intent → Plan → Build → Review → Deploy → Observe → Self Improve**

<p>
  <img alt="warble-bootstrap" src="https://img.shields.io/badge/warble--bootstrap-0F8292">
  <img alt="Reflexion-AI" src="https://img.shields.io/badge/Reflexion--AI-0F8292">
  <img alt="Heron Ops" src="https://img.shields.io/badge/Heron%20Ops-10243A">
  <img alt="Ruffle MCP" src="https://img.shields.io/badge/Ruffle%20MCP-10243A">
  <img alt="ShrikeOps" src="https://img.shields.io/badge/ShrikeOps-0B6572">
  <img alt="FRAKMA-X" src="https://img.shields.io/badge/FRAKMA--X-0B6572">
  <img alt="Human Oversight" src="https://img.shields.io/badge/Human%20Oversight-C87900">
</p>

## Suite

| Product | What it is | Where |
|---|---|---|
| **FRAKMA-X** | Managed MLOps, DataOps, and AI infrastructure | [warblecloud.ai](https://warblecloud.ai/#frakma-x) · [frakma.io](https://frakma.io) |
| **Ruffle MCP** | Kubernetes operations with controlled access | [starling](https://github.com/warbletech/starling) |
| **Reflexion-AI** | Reason and critique. A critic pass does not write. | [playground](https://playground.warblecloud.ai) |
| **Murmuration** | Architecture consulting and modernization | [warblecloud.com](https://warblecloud.com) |

Bring your own cloud. Open building blocks live at [warbleoss.org](https://warbleoss.org). Enterprise governance is a contract with warblecloud, LLC, not a badge on this page.

## Projects in this org

<details>
<summary><code>● Projects(Public flock, names, and what is not claimed yet…)</code> &nbsp; <kbd>expand</kbd></summary>

<br>

| Project | Name note | Role |
|---|---|---|
| [fenward](https://github.com/warbletech/fenward) | Formerly Heron Ops | Read-first Kubernetes MCP. Live cluster state for agents. |
| [thornward](https://github.com/warbletech/thornward) | Formerly ShrikeOps | Manifest and Helm safety gate before production. |
| [starling](https://github.com/warbletech/starling) | Ruffle MCP in public copy | Kubernetes MCP release channel. Source stays in warble-core. |
| [starling-ex](https://github.com/warbletech/starling-ex) | Ruffle EX in public copy | Operator for functions, alerts, and API keys. Chart name stays `starling-ex`. |
| [warble-army](https://github.com/warbletech/warble-army) | warble-flock in public copy | Umbrella for the flock. Repository name has not changed. |
| [warble-linux](https://github.com/warbletech/warble-linux) | | Sandbox Linux images. GPL-2.0. |
| [warbleoss.org](https://github.com/warbletech/warbleoss.org) | | Open-source home. |
| [community](https://github.com/warbletech/community) | | Office hours, working groups, RFCs. |
| [warble-bootstrap](https://github.com/warbletech/warble-bootstrap) | | Org clone script and the deploy map. |
| [warble-conformity](https://github.com/warbletech/warble-conformity) | | Control map and evidence pack. Not a certification and not a regulator opinion. |

**Avirka** is the intended open weight, not today's production model. **Phronix** is internal architecture language, not a marketed product. This organization is **not** a CNCF project. A Sandbox application is a draft until the TOC accepts one filed on [cncf/sandbox](https://github.com/cncf/sandbox).

</details>

## Membership

<p align="center">
  <a href="https://www.linuxfoundation.org/"><img src="assets/lf-horizontal-color.svg" alt="The Linux Foundation" height="28"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://aaif.io/"><img src="assets/aaif-wordmark.svg" alt="Agentic AI Foundation" height="28"></a>
</p>

Silver member of The Linux Foundation and the Agentic AI Foundation. Core Tech Member of the AAIF working groups: Taxonomy & Landscape; Observability & Tracing; Identity & Trust; Governance, Risk & Regulatory; and Agentic Commerce. Membership is not a product certification.

## Community

- [warblecloud.ai](https://warblecloud.ai) · [playground.warblecloud.ai](https://playground.warblecloud.ai) · [warblecloud.com](https://warblecloud.com)
- [warbleoss.org](https://warbleoss.org) · [docs.warblecloud.ai](https://docs.warblecloud.ai)
- Discord: [warble-ai community](https://discord.gg/rmqgFmZCT)
- X: [@warblecloud](https://x.com/warblecloud) · YouTube: [@WarbleTech](https://www.youtube.com/@WarbleTech)
- Contact: [contact@warblecloud.com](mailto:contact@warblecloud.com)

warblecloud, LLC. Fitment on the commercial site is indicative, not a quote.
