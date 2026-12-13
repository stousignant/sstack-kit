# SStack Kit

Operating principles and blueprints for useful, evidence-backed agent work.

This repository contains shared operating preferences and standalone workflow design recipes. The blueprints describe the problem a capability solves, its minimum components, important trade-offs, authority boundaries, and verification checks. Both are intended for deliberate adaptation to your own environment.

**This is guidance, not an installer, skill pack or live automation.** Nothing here grants permission to change systems, move data, spend money, or publish content.

## Operating principles

[CORE.md](principles/CORE.md) describes an opinionated way of working: communication, simple designs, bounded initiative, privacy, and delivery safety. It is a standalone instruction document, not a blueprint or competing agent framework.

Read it and deliberately select or load the preferences that fit your work through your agent's supported instruction mechanism. Keep identity, environment bindings and actual permission grants separate. Loading this file does not authorize actions or override workplace or repository policy.

## Start here

Browse the [blueprint catalog](blueprints/README.md), or start with the capability you need:

- **Clarify an ambiguous request:** [Customer Request to Testable Brief](blueprints/skills/customer-request-to-testable-brief.md).
- **Find relevant context without sweeping everything:** [Bounded Context Retrieval](blueprints/skills/bounded-context-retrieval.md).
- **Deliver a bounded task with evidence:** [Evidence-Backed Agent Delivery](blueprints/skills/evidence-backed-agent-delivery.md).
- **Investigate a failure before choosing a fix:** [Hypothesis-Driven Troubleshooting](blueprints/skills/hypothesis-driven-troubleshooting.md).
- **Check whether a claim is supported:** [Claim-to-Source Verification](blueprints/skills/claim-to-source-verification.md).

The catalog also includes knowledge capture, input trust boundaries, capability maintenance, adoption, and suggested automations.

## How to use a blueprint

1. Read its purpose and boundaries. Confirm that it addresses your actual problem.
2. Supply the local tools, permissions, data sources, and owner decisions it requires. Do not infer authorization from an example.
3. Reconstruct the minimum useful capability rather than copying a private implementation or building every optional component.
4. Exercise its verification cases with synthetic or otherwise approved data before relying on the adaptation.
5. Record observed results and unresolved limitations. A proposed check is not evidence that the workflow ran.

An agent can use a blueprint as design context for a separately authorized implementation. The blueprint does not replace project instructions or an acceptance contract.

## Layout

```text
principles/
  CORE.md         Shared operating preferences, separate from blueprints
blueprints/
  README.md       Detailed catalog and authoring contract
  skills/         On-demand capability designs
  automations/    Designs for scheduled and unattended workflows
```

Each blueprint recipe follows the same seven sections: Purpose, Inputs, Flow, Boundaries, Outputs, Adaptation, and Verification. Worked examples illustrate the design; they are not claims of an installed system or measured performance.

## Contributor validation

Run `just check` before opening a PR; it runs the same checks as CI. It requires [`just`](https://just.systems), Python 3.10+, and the Gitleaks 8.30.1 binary on `PATH` or in `GITLEAKS_BINARY`. `just test` runs only the tests. The underlying commands, run from the repository root:

```sh
python3 scripts/check_docs.py
GITLEAKS_BINARY=/path/to/gitleaks python3 scripts/check_secrets.py --working-tree
GITLEAKS_BINARY=/path/to/gitleaks python3 scripts/check_secrets.py --history
GITLEAKS_BINARY=/path/to/gitleaks python3 -m unittest discover -s tests -v
```

The documentation check enforces the [catalog's authoring contract](blueprints/README.md), catalog coverage, and local file links. It supports plain inline and explicit reference file links, fenced/inline code, and public-looking HTTPS targets; ambiguous or unsupported syntax fails. Local anchor fragments and angle-wrapped local destinations are unsupported and rejected rather than treated as verified. HTTPS targets are syntax-checked, not fetched.

Use a clean checkout: local ignored/untracked files participate in validation, and symlinks are refused (including those in a local virtual environment). Gitleaks uses its default detector and path allowlists; some paths such as lockfiles, images, and paths containing `gitleaks.toml` remain excluded, including in history. The working-tree scan separately includes the root scanner-control files under safe staging names. It does not verify credentials with live services, certify owner-private disclosure safety, or guarantee detection of every secret. Hosted CI runs after upload and cannot replace a pre-publication review. These checks are repository validation tooling, not an installer or runtime integration.

## Scope

The current kit is documentation-only. It does not include an installer, runtime integrations, credentials, scheduler configuration, or automated deployment. Choose those bindings in the environment that owns the work, and keep its privacy and approval rules intact.
