---
name: flow-docs-sync
description: Use when creating project overview and source-linked flow diagrams for humans and AI agents, maintaining their correspondence to code, or auditing documentation drift.
license: MIT
---

# Flow documentation synchronization

Respect project gates and authorization. Installation does not migrate checkers,
hooks, scope, budgets or reviews, start agents or protect merges.

- **Audit** source, mappings, contracts and evidence. Report drift and coverage
  gaps without edits. A green check cannot establish behavior or independence.
- **Adopt** using [layout](references/enforcement-contract.md#project-file-layout)
  and [inventory](references/enforcement-contract.md#adoption-inventory-and-staged-rollout).
  Preserve root AGENTS.md and add actual reading links. Connect overview stages to
  flows and map decisions, errors, recovery and side effects to source symbols.
  Record gaps and test controls. Keep adoption separate from unrelated delivery.

## Maintain

1. Before edits read project rules, flow index, affected manifest entries,
   dependencies, flows and owning contracts. Verify unknown baselines from source.
   Keep WIP pending. Report defects without rewriting intent. Prepare routine
   updates in the current context without a separate agent.
   For small changes, use one tool call to read the index, contracts, manifest,
   affected source, example flow and Git status together. In the next call write
   the changes only after pinning and filtering impact. Run checks in order,
   stop on failure and preserve diagnostics. Expand if
   inputs are missing or checks fail. Prefer targeted diagnostics over script dumps.
   When generating a flow, trace each exit against source. Preserve exact data
   transformations (including delimiters), side-effect order and failure cleanup.
   Map each node to its path and, in AST mode, symbol. For new Python files register
   path and kind=python initially, or kind=file without mappable symbols.
   Let snapshot populate hashes and symbols.
2. Pin one trusted base and exact candidate. Once stable, update affected flows,
   mappings and registrations. Keep local tests/config in feature policy_inputs.
   Isolate partial staging first. Worktree-only `snapshot` refreshes all registered
   sources. Stage only intended updates for index delivery.
3. Run `python3 tools/flow-docs/flow_checker.py explain --base <sha> [--staged]`.
   Use [the same mode](references/enforcement-contract.md#cli-and-staged-hook)
   for packet and check. Resolve stale_sources and structural errors before review.
   Reuse only evidence bound to unchanged inputs, dependencies and environment.
4. Require independent first review for every new feature even with
   `requires_review: false`. Either base or candidate can require review.
   First review alone does not change the maintenance flag. Set true for critical
   contracts, security, data loss and mandated cases.
   Document risk and authorized policy changes. Only established low-risk
   maintenance may skip review after source verification.
5. For missing required reviews follow [scope and budget](references/reviewer-prompt.md)
   with `packet --base <sha> --feature <id>`, relevant diff, direct context,
   dependency contracts and test evidence. Verify independence externally.
   Import only unchanged complete passes for final fingerprints. Preserve failures.
   Require `docs/flow-evidence/reviews/<feature>/<fingerprint>.json`, matching
   identity and verdict, empty findings, nonempty evidence and a limitations list.
   Both lists contain nonblank strings. A misplaced or malformed record is invalid.
   Reuse complete, current evidence. Retry only after a concrete fix or restored
   missing material within the shared budget, even if the fingerprint is unchanged.
6. Run `check --base <sha>` and project gates. In existing evidence record base,
   candidate commit or snapshot identity, feature IDs, fingerprints, source status, mechanical result, required
   or optional review, runtime, visual and human approvals separately. Report
   missing access and usage including retries. Unknown usage cannot prove savings.

## Change filtering and synchronization gate

Apply [impact rules](references/enforcement-contract.md#change-filtering-and-review-cost).
For workflow optimizations require measured end-to-end token savings, greater
repeatability and higher correctness together. Include all agents and retries.
Hold scope fixed. Ties or missing evidence cannot demonstrate improvement.
