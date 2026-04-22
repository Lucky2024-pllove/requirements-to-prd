# requirements-to-prd

**Fragmented input → full PRD (seven-layer methodology) × optional Feishu `lark-cli` delivery**

An open **SKILL.md** skill for agents: turns rough requirements into a shippable **Markdown PRD**. If you explicitly ask to publish to Feishu, the agent should **actually run** official **`lark-cli`** and return links or errors—**do not** claim “saved to Feishu” without invoking the CLI.

⬇️ [中文](README.md) · `skill` · `prd` · `lark-cli` · `agent-agnostic`

---

## Table of contents

- [What it solves](#what-it-solves)
- [Before / After](#before--after)
- [One-liner prompt](#one-liner-prompt)
- [Flow (summary)](#flow-summary)
- [Prerequisites & install](#prerequisites--install)
- [How to use](#how-to-use)
- [Example prompts](#example-prompts)
- [Repository layout](#repository-layout)
- [Dependencies](#dependencies)
- [Agent compatibility](#agent-compatibility)
- [Security & privacy: do not commit](#security--privacy-do-not-commit)
- [Disclaimer](#disclaimer)
- [Contributing & license](#contributing--license)

---

## What it solves

Early-stage product work often starts with **fragments**. Teams still need a **complete, testable PRD** that supports planning, estimation, and prioritization for design, engineering, QA, and stakeholders. If you use Feishu, you may also want the PRD **in Docs or Wiki** without copy-paste drift.

**requirements-to-prd** encodes the seven-layer narrative (opportunity → problem → insight → solution → expression → prioritization & versions → validation), plus EARS / GWT, scope, and a checklist in `SKILL.md`. Feishu operations go through **`lark-cli`** and the mirrored lark notes under `references/`. **Without Feishu setup, the deliverable stays Markdown only.**

---

## Before / After

| | Bullet lists in chat only | With this skill |
|---|---------------------------|-----------------|
| **Structure** | Loose text, weak acceptance alignment | Seven-layer template + required sections (priority, Out of Scope, metrics) |
| **Requirements** | Vague adjectives | EARS, Given-When-Then, NFR/data/permission hooks |
| **Feishu** | Manual paste | Optional: `lark-cli` to docs/wiki (**must** actually run CLI) |
| **Offline CLI help** | Constant web search | `references/` holds methodology + lark snapshots |

---

## One-liner prompt

```
I have a product requirement below. Follow the requirements-to-prd SKILL.md seven-layer template
and output a full PRD in Markdown in this chat only—do not assume Feishu write access.
```

If `lark-cli` is installed and you want Feishu export, add: “After I confirm, follow references/lark-cli.md, run lark-cli to create/update the doc or wiki node, and return the link or the full error.”

---

## Flow (summary)

```mermaid
flowchart LR
  U[Requirement snippets] --> S[SKILL.md 7-layer template]
  S --> M[Markdown PRD]
  M -->|default| C[Chat or local file]
  M -->|optional| L[lark-cli docs / wiki]
  L --> F[(Feishu doc or wiki)]
  R[references/ notes + lark snapshots] -.-> S
  R -.-> L
```

---

## Prerequisites & install

| Prerequisite | Role | Required? |
|--------------|------|-----------|
| Agent with **SKILL.md** support (Cursor, Claude Code, …) | Run the skill | **Yes** |
| **Node.js** + `@larksuite/cli` (`lark-cli`) | Write to Feishu | Only if **exporting to Feishu** |
| Feishu app + user/app auth, scopes | Open APIs | Only if **exporting to Feishu** |

**Recommended**: add this folder to your agent skills path, or `git clone` beside your project. Before first Feishu write: `lark-cli config init`, `lark-cli auth login`—details in [references/lark-shared-SKILL.md](references/lark-shared-SKILL.md) and [references/lark-cli.md](references/lark-cli.md).

---

## How to use

### 1. PRD in chat / local file only (no Feishu)

Ask for **full Markdown** or a path to save locally; **do not** invoke `lark-cli`. Open [references/methodology.md](references/methodology.md) / [references/diagram-guide.md](references/diagram-guide.md) as needed.

### 2. After the PRD is stable, publish to Feishu

1. Confirm login and scopes (`lark-shared`).  
2. For wiki: supply or parse **parent node** / **space_id** (placeholders: [references/wiki-archive-defaults.en.md](references/wiki-archive-defaults.en.md)).  
3. Use `docs +create`, `wiki +node-create`, etc. per **your installed CLI**; the agent must rely on real terminal output, not invented `doc_url` values.

---

## Example prompts

| Goal | Example |
|------|---------|
| PRD only | “Requirement: … Follow SKILL.md; §5 EARS with IDs; §10 GWT; §11 MVP/Out of Scope.” |
| PRD + diagrams | “If diagram-guide says to draw, add Mermaid flow + data/relationship sketch.” |
| Feishu | “After sign-off, use lark-cli under my parent wiki node to create the doc from this Markdown; paste errors verbatim on failure.” |

---

## Repository layout

| Path | Role |
|------|------|
| [SKILL.md](SKILL.md) | Main skill: when to use, principles, layer mapping, PRD template, checklist |
| [references/](references/README.en.md) | Methodology, `lark-cli` map, wiki placeholders, lark-* snapshots |
| [demo/](demo/README.md) | Fixed input [input-requirement.md](demo/input-requirement.md), gold file [expected-prd.md](demo/expected-prd.md), [TEST-RUN.md](demo/TEST-RUN.md) |
| [README.md](README.md) / [README.en.md](README.en.md) | This doc (zh/en) |
| [LICENSE](LICENSE) | MIT (original work in this repo; see below + upstream snapshots in `references/`) |

---

## Dependencies

| Dependency | Role | Required? |
|------------|------|-----------|
| SKILL.md-capable agent | Conversational execution | **Yes** |
| [@larksuite/cli](https://github.com/larksuite/cli) | Feishu writes | Only for Feishu export |
| Feishu Open Platform app + grants | APIs / user context | Only for Feishu export |

This repo **does not** vendor `lark-cli` source; it only documents CLI behavior.

---

## Agent compatibility

The skill is a plain `SKILL.md` pack **not tied** to one vendor. Typical use: place the folder in a project or global skills directory per your client’s docs (Cursor, Claude Code, etc.).

---

## Security & privacy: do **not** commit

Do **not** store credentials that enable app impersonation or account takeover. **Public** branches should also avoid real tenant resource IDs.

| Category | Notes |
|----------|--------|
| **App secrets** | Feishu **App Secret**, OAuth **client_secret**, etc.—secret store only. |
| **Private keys** | RSA/EC keys, `.pem`, JWT signing secrets. |
| **Tokens** | Full **user_access_token**, **tenant_access_token**, **refresh_token**, etc.—redact examples. |
| **Resource IDs** | Real **`space_id`**, **`parent_node_token`**, **`file_token`**—use placeholders in public repos (`wiki-archive-defaults*.md`). |

Treat `auth login` output per [references/lark-shared-SKILL.md](references/lark-shared-SKILL.md): **never** print secrets/tokens in plain text to untrusted sinks.

---

## Disclaimer

Outputs are **planning and alignment aids**, not legal sign-off, compliance guarantees, or executive approval—your team still owns the decision.

---

## Contributing & license

Issues and PRs are welcome for documentation updates and example commands aligned with the current `lark-cli` behavior.

- **Original work in this repo** (`SKILL.md`, `demo`, non-upstream `references` notes): licensed under the root [LICENSE](LICENSE) (**MIT**). You may replace `Copyright (c) 2026 requirements-to-prd contributors` with your **copyright holder** (individual or organization).  
- **Files copied into `references/`** from upstream (e.g. `lark-cli-README.zh.md`, some `lark-*-SKILL.md`): follow **their** licenses and attribution; the root MIT license does not supersede upstream terms—see [references/README.en.md](references/README.en.md).
