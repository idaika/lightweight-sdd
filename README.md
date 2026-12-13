# Lightweight SDD

Framework version: `2.0.0` | License: [MIT](LICENSE)

AI coding agents make a typo fix and a change to authentication equally fast. Teams
usually answer with no process, so risky changes ship unreviewed, or with one heavy
process for everything, which people skip for small fixes.

Lightweight SDD (spec-driven development) scales the process to the risk of each change.

## How it works

Every change is first classified into one of four levels:

| Level | When | What it requires |
| --- | --- | --- |
| **L0** Mechanical | No functional effect | Implement, focused check |
| **L1** Quick (default) | A fix or small capability with one to three clear acceptance criteria | Implement, focused check |
| **L2** Feature | A new flow, unclear requirements, or work across several areas | Spec and plan, standard check |
| **L3** Critical | Security, permissions, public contracts, migrations, data loss, or delivery controls | Spec and plan, broad check, independent review |

Every level is checked with real commands. Risk rules based on file paths stop a risky
change from being classified too low.

```mermaid
flowchart LR
    A[Classify: L0-L3] --> B{L2 or L3?}
    B -- yes --> C[Spec and plan]
    B -- no --> D[Implement]
    C --> D
    D --> E[Verify with real commands]
    E --> F{L3?}
    F -- yes --> G[Independent review]
    F -- no --> H[Pull request and sdd-gate]
    G --> H
```

For example:

| | Typo fix in the docs | Change under `src/auth/` |
| --- | --- | --- |
| Level | L0: no functional effect | L3: security boundary, set by the `**/auth/**` path rule |
| Before coding | Nothing | A spec with acceptance criteria and a plan with a verification strategy |
| Verification | Focused: the affected check | Broad: also contracts, permissions, and failure cases |
| Review | No extra step | Independent review by another person or a fresh agent session, with its limitations recorded |
| Record | The pull request description | `docs/specs/<change-id>/spec.md` and `plan.md`, plus the pull request |

The exact rules are in [AGENTS.md](AGENTS.md).

## What you get

- Five agent workflows (investigate, spec, plan, implement, verify) for Claude Code,
  Codex, Cursor, and Copilot VS Code, all generated from one shared source.
- Deterministic local checks: documentation, change level, and registered product checks.
- Risk rules by file path, for the framework and for your product.
- An optional GitHub Actions gate, `sdd-gate`, that applies the same rules to every pull request.

## Quick start

Requirements: Git and Python 3.10+. Products adopt the framework with the installer,
not by copying this repository, which also holds the manual, the adapter generator, and
its own change history.

1. In your product repository, create a change branch (for example
   `chg-000-install-sdd`) with a clean worktree.
2. From a checkout of this repository, preview and then run the installer:

   ```bash
   python3 scripts/install --target PATH --clients claude --dry-run
   python3 scripts/install --target PATH --clients claude
   ```

   Clients: `claude`, `codex`, `cursor`, `copilot-vscode` (comma-separated).
3. In the product, check the framework: `python3 scripts/verify standard --target framework`.
4. Open the install as a pull request and merge it under the
   [bootstrap exception](docs/development/ci-enforcement.md#3-establish-the-initial-trusted-version):
   its CI gate cannot pass yet, because the base has no framework.

New repository, file collisions, Windows, the `pre-push` hook, GitHub settings, and
upgrades: see the [adoption guide](docs/manual/02-adoption.md).

## Daily use

Call the workflows from your agent: `/sdd-<phase>` in Claude Code, Cursor, and Copilot
VS Code; `$sdd-<phase>` in Codex.

| Workflow | Use it to |
| --- | --- |
| `/sdd-investigate` | Find the cause of a bug or uncertainty before fixing it. |
| `/sdd-spec` | Write what to build and its acceptance criteria (L2/L3). |
| `/sdd-plan` | Turn a spec into a plan with a verification strategy (L2/L3). |
| `/sdd-implement` | Implement an authorized change. Always invoked explicitly. |
| `/sdd-verify` | Check the change against its criteria and record the evidence. |

## Where to go next

| If you want to | Read |
| --- | --- |
| Understand the concepts and see a full example | [Manual](docs/manual/README.md) |
| Adopt the framework in a product | [Adoption guide](docs/manual/02-adoption.md) |
| Set up agents and the independent review | [Agents](docs/manual/05-agents.md), [compatibility](docs/development/agent-compatibility.md) |
| Activate the CI gate | [CI enforcement](docs/development/ci-enforcement.md#activation-sequence) |
| Know the exact gates and exceptions | [Methodology](docs/development/methodology.md) |
| Maintain this framework | [Maintenance](docs/manual/maintenance.md) |

The [documentation index](docs/README.md) identifies each canonical source.

## Commands

Framework commands are listed in [docs/development/commands.md](docs/development/commands.md).
Product commands belong in this section of a product's own README, next to the checks
registered in `.sdd/verification.json`. This framework repository has no product, so it
registers none.

## What is intentionally left out

No application stack, product check, deployment, user secret, or external connector is
included. The installer does not activate remote CI or ruleset enforcement. There is no
automatic all-phases command, mandatory third feature artifact, or extra approval system.
