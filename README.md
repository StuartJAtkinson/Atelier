# Atelier

The **Atelier Suite** — architectural alignment, domain siloing, and design-system governance across Stuart's software ecosystem.

> **Name note:** *Atelier* (the workshop) is the canonical umbrella. If you ever want an alchemical/classical subtitle for the culminated suite, **`Opus`** (*Magnum Opus*), **`Compendium`**, or **`Organon`** (Aristotle's unified instrument of thought/tools) fit cleanly.

## Suite Silos (Where Features Belong)

| Silo | Domain | Primary Repo(s) | Responsibility |
| :--- | :--- | :--- | :--- |
| **Oikos** | Habitat & Compute | `Atelier-Oikos` (+ `homelab-designer`, `shellmap`) | Anatomical house twin (`Location → Building → Room → Furniture → Surface → Object → Network → Bare Metal → OS → Hypervisor → Container → App`) + Home Assistant schema + ingress DAG |
| **Nidus** | Body & Vessel | `traintenance` (future `Atelier-Nidus`) | Physical training, health, biometrics, and body-level life logging |
| **Nous** | Mind & Self | `multitudes`, **Atelier-Nexus** (`blackbook`), `Atelier-Catalyst` | Identity silos, memory, contacts, cognition, and personal knowledge |
| **Harness** | Agent & Repo Ops | `Atelier-Harness`, `Atelier-Synthesis`, `Atelier-Model-Lab`, `Atelier-Anarchist` | Governed TUI agent sessions, subscription concurrency leases, multi-phase automation |
| **Standard** | Style & Workflow | `atelier-style-guide` | W3C DTCG tokens (`#0f1117` Web / `#00BCD4` TUI), side-by-side full-width layouts, deterministic stepped waterfall |
| **Feeds** | External Truth | `git-suite`, `Home Assistant`, `HomeBox`, `NetBox`, `LibreNMS`, `Kutt` | Curated repos, room areas, physical inventory, IPAM/DCIM, SNMP, and permanent QR short-links |

## Alignment Rule

Every new feature or app must land in **one primary silo** in [`suite.json`](suite.json):
1. Physical spaces, hardware, networking, or compute shells → **Oikos**
2. Health, workouts, or body telemetry → **Nidus**
3. Identity, social graphs, notes, or cognitive workflows → **Nous**
4. Agent execution, model routing, or repo automation → **Harness**
5. Shared visual tokens, nav rings, or stepped-pipeline patterns → **Standard** (`atelier-style-guide`)
