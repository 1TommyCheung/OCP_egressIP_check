# OCP 4.20 EgressIP Diagnostic Runbooks

## What This Project Is

Two Claude-driven diagnostic runbooks for OpenShift Container Platform 4.20 EgressIP issues, backed by a local knowledge base. Claude follows these runbooks interactively on live customer clusters.

## Disclaimer Announcement — MANDATORY

**Before starting ANY runbook, you MUST present the following disclaimer to the user and wait for acknowledgement:**

> **IMPORTANT DISCLAIMER:** This toolkit is an unofficial community reference provided "AS IS" with no warranty. It is NOT endorsed, supported, or maintained by Red Hat, Inc. You are solely responsible for understanding each command, validating against official Red Hat documentation, ensuring change management approvals, and having a rollback plan. The authors disclaim all liability for any damage resulting from use. Do you acknowledge and wish to proceed?

**Do not execute any commands until the user explicitly acknowledges the disclaimer** (e.g., "yes", "ok", "acknowledged", "proceed"). If the user declines, stop and do not run the runbook.

## How to Use

### Flow: Always gather environment background FIRST

**Before selecting or running any runbook, you MUST gather the following from the user:**

1. **Platform:** Ask — "Is your cluster on AWS, bare metal, or vSphere?"
2. **OCP version:** Ask — "What OCP version are you running?" (e.g., 4.20.5)
3. **Intent:** Ask — "Are you setting up EgressIP for the first time, or troubleshooting a broken EgressIP?"
4. **Cluster access:** Ask — "What is the cluster API URL? And do you have credentials for `oc login`?"
5. **Context (if troubleshooting):** Ask — "What symptom are you seeing? Has EgressIP ever worked? Any recent changes (reboot, upgrade)?"

**Do not proceed until you have at minimum: platform, OCP version, intent, and cluster access details.**

Once you have the background, follow this sequence:
1. Present the disclaimer and get acknowledgement
2. Select the correct runbook based on intent
3. Read the runbook and knowledge base
4. Log into the cluster and begin

### Before EgressIP is enabled (pre-requisite validation)
1. Gather environment background (above)
2. Present the disclaimer and get acknowledgement
3. Read `runbooks/01-pre-requisite-check.md` from start to finish before running any commands
4. Read relevant knowledge base files in `knowledge-base/` for context on expected behavior
5. Follow the runbook step-by-step, saving all outputs to `collected-data/`

### When EgressIP is broken (diagnostic troubleshooting)
1. Gather environment background (above)
2. Present the disclaimer and get acknowledgement
3. Read `runbooks/02-diagnostic.md` from start to finish before running any commands
4. Read relevant knowledge base files in `knowledge-base/` for context on failure modes
3. Follow the runbook step-by-step, starting with the Quick Triage fast path
4. Cross-reference findings against `knowledge-base/troubleshooting/` articles

### Resuming an interrupted session
1. Read `collected-data/checkpoint.yaml` to see which steps were completed
2. Skip completed steps and continue from where you left off
3. Re-authenticate with `oc login` if the session expired

## Hard Rules

### Security — NEVER VIOLATE THESE
- **NEVER** persist authentication tokens, bearer tokens, OAuth tokens, passwords, kubeconfig contents, or `Authorization:` headers to any file in this project
- **NEVER** copy or echo the contents of `~/.kube/config` into any project file
- All files saved to `collected-data/` MUST include this header as the first line:
  `# SENSITIVITY: CUSTOMER INTERNAL — do not attach to public systems unredacted`
- Strip bearer tokens and secrets from all command output before saving

### Read-Only Diagnostics
- **NEVER** execute OVN/OVS write commands during diagnostics. Forbidden commands include:
  - `ovn-nbctl set`, `ovn-nbctl create`, `ovn-nbctl destroy`
  - `ovs-vsctl del-flows`, `ovs-vsctl add-flow`, `ovs-ofctl mod-flows`
  - Any command that modifies cluster networking state
- All diagnostic commands are strictly read-only inspection
- If a remediation step requires a write operation, present the command to the user and ask for explicit confirmation before executing

### File Naming Convention
All output files (diagrams, reports, collected data) MUST be prefixed with the date and a short cluster identifier:

**Format:** `YYYY-MM-DD-<cluster-id>-<filename>.<ext>`

- **Date:** The date the runbook is executed (e.g., `2026-05-12`)
- **Cluster ID:** A short identifier derived from the cluster name or API URL (e.g., `ocp-prod`, `ocp-stzmh`, `cluster-abc`). Ask the user for a short name, or derive from the API hostname (e.g., `api.ocp.stzmh.sandbox.opentlc.com` → `ocp-stzmh`).

**Examples:**
- `diagrams/2026-05-12-ocp-stzmh-current-state.html`
- `diagrams/2026-05-12-ocp-stzmh-egressip-enabled.html`
- `collected-data/2026-05-12-ocp-stzmh-cluster-info.yaml`
- `collected-data/2026-05-12-ocp-stzmh-pre-requisite-report.html`
- `collected-data/2026-05-12-ocp-stzmh-diagnosis-summary.html`
- `collected-data/2026-05-12-ocp-stzmh-checkpoint.yaml`

This ensures multiple diagnostic sessions (different dates or different clusters) don't overwrite each other, and files can be easily identified when shared or archived.

### Data Handling
- Write checkpoint state to `collected-data/<DATE>-<CLUSTER>-checkpoint.yaml` after completing each runbook step
- Save all command outputs to `collected-data/` as YAML (structured data) or TXT (raw logs), all prefixed with date and cluster ID
- **Generate all diagrams and reports as self-contained HTML files.** Use the templates in `templates/` as the starting point:
  - `templates/pre-requisite-report-template.html` — Runbook 1 report
  - `templates/diagnosis-summary-template.html` — Runbook 2 report
  - `templates/report-styles.css` — shared CSS reference
  - Replace `{{PLACEHOLDER}}` values with actual collected data
  - All styles must be inlined in the HTML (self-contained, no external CSS)
  - HTML is the primary output format — Markdown may be generated as secondary

## Knowledge Base

The `knowledge-base/` directory contains offline copies of EgressIP documentation:
- `official-docs/` — Red Hat product docs for OCP 4.16–4.20, ROSA, OKD
- `official-docs/oc-cli-core-commands.md` — Full `oc` CLI reference (get, exec, debug, logs, label, apply, delete, patch, auth, etc.) for OCP 4.19–4.20
- `official-docs/oc-cli-adm-commands.md` — Full `oc adm` CLI reference (cordon, drain, taint, must-gather, inspect, policy, upgrade, etc.) for OCP 4.19–4.20
- `troubleshooting/` — Red Hat KB articles for common EgressIP issues
- `upstream/` — OVN-Kubernetes design docs and source code walkthroughs
- `community/` — Hands-on blog posts with debugging commands

Read the relevant knowledge base files BEFORE running diagnostic commands. The cluster may be air-gapped, so you cannot fetch documentation at runtime.

## Key OCP 4.20 Facts

- **CNI:** OVN-Kubernetes (default since 4.12+). Do NOT use SDN commands (`oc get hostsubnet`, etc.)
- **EgressIP health probes:** TCP port 9, configurable via `reachabilityTotalTimeoutSeconds` (0 disables)
- **UDN support:** EgressIP on primary user-defined networks uses different router naming (`GR_<network>_<node>`) and policy priority (95 vs 100)
- **Known bugs:** OCPBUGS-59531 (dual-assignment race), OCPBUGS-62273/65618 (stale GARP after reboot)
- **AWS:** Control plane EgressIP is unsupported. `aws` CLI is not available — generate hand-off commands for the customer
- **Node debug:** `oc debug node/` requires `system:node-debugger` role — fall back to manual hand-off if unavailable
