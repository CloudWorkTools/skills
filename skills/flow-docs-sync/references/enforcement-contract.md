# Checker and enforcement contract

The bundled Python-stdlib checker supplies reusable mechanical checks. It verifies neither semantic correctness nor reviewer authenticity. Project adoption also needs complete source coverage, agent discovery, appropriate review and candidate-specific CI/merge settings.

## Project file layout

Reuse existing authoritative requirements and contracts. Record actual paths in
the flow index; installing this package does not migrate an adopted project's
scope, hook, checker or approval rules.

| Path | Responsibility |
| --- | --- |
| `AGENTS.md` | Short project reading/delivery rule and pointers |
| `docs/flows/README.md` | Human-readable project purpose, overview diagram, feature index, source/contract links and explicit adopted scope/gaps |
| `docs/flows/<feature>.mmd` | Behavior branches and source navigation; `.puml` for an explicitly chosen supported PlantUML flow |
| `docs/flow-manifest.json` | Machine inventory, mappings, dependencies, input fingerprints and current passing pointers |
| Existing owning contract, otherwise `docs/flows/contracts.md` | One source of truth for intended boundaries, errors and invariants |
| `docs/flow-evidence/reviews/<feature>/<fingerprint>.json` | Unchanged complete passing reviewer object |
| `docs/flow-evidence/runtime/<feature>/<scenario>.md` | Optional additional external-behavior record; supporting artifacts beside it |
| Existing PR/task/CI evidence | Attempts, test commands/input identities, runtime results and usage; retained outside source/policy fingerprints |
| `tools/flow-docs/` | Complete bundled checker, parser and parser requirements |
| Existing CI/hook integration | Actual candidate validation; strict commit hook only under an explicitly selected commit boundary |

Record initial adoption once in existing durable evidence, or
`docs/flow-evidence/adoption.md` when a standalone record is useful. Maintenance
does not require another adoption/baseline report. Raw history can stay in Git or
retained artifacts while the active manifest lists current passing pointers;
removing stale pointers never approves a feature or deletes its raw history.

During project setup after installation, add or update one short flow-reading
section in the project's root `AGENTS.md`. Create the file when absent; preserve
unrelated content and update the existing section in place on repeated adoption.
Use actual generated paths and working links. Resource installation alone does
not edit a consuming project's instructions; the adopting agent performs this
step before declaring project setup complete.

Adapt this compact root rule to actual paths:

```markdown
## Flow documentation
Before editing, read [project overview](docs/flows/README.md), then the affected feature
flow and owning contract. Use node mappings in docs/flow-manifest.json to locate
source files and symbols; verify changed or missing context against code.
Before delivery, synchronize affected flows and run the project's flow checks.
See [flow policy](docs/flows/README.md) for triggers and required approvals.
```

Keep detailed commands, delivery/review policy and coverage gaps in the linked
flow index. Preserve stricter existing instructions until an explicit migration
is authorized. Verify the added links and an agent's overview-to-flow-to-source
navigation; file presence alone does not establish discovery or comprehension.

## Reader navigation and correspondence

The overview in `docs/flows/README.md` explains purpose, entrypoints, core
control/data flow, module responsibilities and external systems. Link its stages
to feature flows. Keep detailed branches in those flows instead of crowding the
overview. The overview is a navigation aid, outside the portable flow parser;
inspect its rendered output when tools exist and report visual checks separately.

Each feature flow describes actual branch conditions, important side effects,
errors, cancellation and recovery where applicable. All checked nodes map to
source paths and qualified symbols in AST modes, or files in file mode. Use
symbol identity as the durable locator; line numbers are optional hints. Verify
that an AI agent can follow a decision node to the controlling implementation.

In existing task/CI evidence record the trusted base, candidate revision or
snapshot identity, affected fingerprints and source-verification outcome.
Distinguish unchanged inputs, changed inputs pending interpretation and documents
verified against source. Independent review has its own status. Hash equality
establishes correspondence to recorded inputs, not semantic correctness.
A source change with no necessary diagram change still needs a recorded
source-based explanation from the maintaining agent.

## Manifest version 1

The default path is `docs/flow-manifest.json`. Paths are repository-relative and must remain inside the repository. Register each source explicitly; source inventory is derived independently from Git and the scope patterns. `snapshot` refreshes registered hashes, without registering unknown files, creating reviews or staging changes.

This is an initial skeleton; run `snapshot` to populate source fingerprints before checking:

```json
{
  "version": 1,
  "scope": {"include": ["src/*"], "exclude": {}},
  "sources": [{"path": "src/jobs.py", "kind": "python"}],
  "features": [{
    "id": "job.run",
    "flow": "docs/flows/job.run.mmd",
    "requires_review": true,
    "mappings": [
      {"node": "A", "path": "src/jobs.py", "symbol": "run"},
      {"node": "B", "path": "src/jobs.py", "symbol": "run"}
    ],
    "depends_on": []
  }],
  "reviews": [],
  "policy_inputs": ["AGENTS.md", "tools/flow-docs/flow_checker.py"],
  "limits": {"nodes": 25, "branch_depth": 8}
}
```

`requires_review` is a per-feature boolean. Omission means `true` for backward
compatibility. Every feature absent from the trusted base requires independent initial review, even with an explicit false flag; subsequently
ordinary low-risk maintenance may explicitly use `false`. Keep `true` for
important cross-module contracts, security/data-loss risk and project-required
review. Record risk decisions in existing task evidence; the checker validates
the declared policy, not risk classification. Raise the flag before delivering
new risky behavior and propagate required assurance to affected boundaries.

Changing `true` or omitted to `false` still requires a current independent review
against the strict base, plus authorization to migrate existing project rules.
Only after the migration is included in the trusted comparison base can ordinary changes omit independent review. A migration commit on the same PR does not relax that PR's strict base.
Changing a flag affects the feature fingerprint and declared dependents.
Optional review never disables inventory, integrity, mapping or syntax checks.
A stale/failed optional review remains historical evidence, not a current pass;
any demonstrated unresolved mismatch still prevents a source-verified claim.

`scope.include` uses case-sensitive shell-style `fnmatch` patterns over full relative paths. Choose patterns that account for all first-party behavioral inputs; `src/*` is only an example. `scope.exclude` maps narrow patterns to reviewable reasons. Changes to scope/policy affect review obligations; excluding first-party logic leaves whole-project coverage incomplete.

A `python` source records raw `md5`, normalized module `context_hash` and a `symbols` object mapping qualified names to SHA-256 AST hashes. A `file` source records raw `md5` and uses whole-file impact. Symbol names follow Python definitions, for example `run` and `Worker.run`; use the checker's computed inventory rather than guessing. Node mappings may identify a containing symbol for start/end/decision nodes. File-mode mappings omit `symbol` and use the whole file.

A `tree-sitter` source adds an explicit `language`, with `context_hash` and `symbols` populated by the bundled adapters. For example: `{"path":"src/cart.tsx","kind":"tree-sitter","language":"tsx"}`. Tree-sitter mappings require a real computed `symbol`, like native Python. Display navigation as `path#symbol` when useful; the manifest stores those fields separately.

Every declared node must be mapped, every mapping must reference a real node/input/symbol, and discovered Python functions cannot silently remain uncovered. Shared call dependencies require explicit `depends_on` feature links; the checker does not infer a complete call graph. Use file-level mode when dependencies or dynamic behavior cannot be safely bounded.

To remove a feature, retain its ID and historical flow with `retired: true` and empty `mappings`. Retirement follows the declared review policy and must preserve explicit disposition. Deleting its record entirely loses historical responsibility and is rejected. Retired flows remain parseable history and do not claim current source-node mappings.

## AST impact and fingerprints

AST normalization ignores comments, source locations and layout; it retains runtime syntax, including docstrings. Refresh raw MD5 after cosmetic edits, but unchanged AST content alone creates no semantic review obligation.

A symbol body change affects its mapped features and declared dependents. Module-context changes, such as imports, globals, definition headers/defaults/decorators or class context, conservatively affect all features mapped to the module. File-level mode affects every feature mapped to that file. New symbols and files still need explicit coverage after a snapshot refresh.

Review fingerprints bind the base identity, scope/policy, affected feature metadata, flow contents, relevant source semantics and dependent-feature contents. Raw file-level inputs remain byte-sensitive. Review output records are excluded from their own fingerprints. Source/flow/mapping/test/checker or policy changes invalidate affected evidence; a timestamp or hash update is insufficient approval.

Reserve global `policy_inputs` for genuinely shared review/checker policy. Feature records may declare their own `policy_inputs` for tests, fixtures, configuration and supplementary contracts; their bytes bind that feature and its declared dependents. Paths are unique safe relative files. Manifests without this field retain legacy fingerprints. Navigation-only prose is not automatically global behavior policy. Keep actual behavior-bearing inputs bound, and review scope/policy migrations rather than moving or dropping inputs to preserve a pass. Preserve input versions and execution separately; final checks still target the actual candidate.

## Change filtering and review cost

The [maintenance workflow](../SKILL.md#change-filtering-and-synchronization-gate) distinguishes local mechanical checks from agent review. Source MD5 tracks file-byte integrity; normalized syntax hashes filter supported cosmetic edits before feature fingerprints determine review obligations. The checker does not use diff size or ask an agent to classify every changed line.

| Change | Mechanical impact | Flow and review obligation |
| --- | --- | --- |
| Ordinary source comments/formatting in an AST mode, with normalized syntax and other bound inputs unchanged | Raw MD5 becomes stale; refresh with `snapshot` | Keep flows; no new semantic review. Candidate checks still run. |
| Symbol body, branch, operator or literal | Changed symbol hash affects mapped features and declared dependents | Verify affected features from source; edit only flows/contracts whose behavior changes. Record unchanged-flow reasoning. Independently review only required features. |
| Imports, globals, defaults, decorators or other module context | Context hash affects every feature mapped to that file and their declared dependents | Inspect the broader affected scope with full context. |
| File-mode input, including its comments/whitespace | Byte-sensitive file hash affects every mapped feature and declared dependents | Conservative impact applies; file mode has no cosmetic filter. Review follows feature policy. |
| Flow bytes, mappings, dependency links or scope/policy | Bound content changes affected fingerprints; flow bytes are not AST-normalized | Reverify affected synchronization obligations even when source logic is unchanged; independent review follows feature policy. Policy changes can affect all features. |
| New source/symbol or missing mapping | Inventory/mapping validation fails independently of `snapshot` | Register and map inputs before passing; no hash refresh can hide missing coverage. |

Python docstrings remain AST content. Whitespace inside literals and recognized Tree-sitter directive comments can affect behavior or tooling, so they are retained. Conversely, syntactically different but behaviorally equivalent code can still trigger review; syntax hashing does not decide runtime equivalence. Remote API changes with unchanged local inputs need separate runtime evidence.

The cost reduction is fewer unrelated flow rewrites and semantic-review calls. Reviewers need complete relevant base/candidate sources, direct module context, dependency contracts, flows and test evidence. They expand to dependency implementation when the boundary cannot be established from those contracts; transitive hashing does not make every unrelated dependency line mandatory reading. `depends_on` must account for cross-feature impact. Whole-file mode cannot recover an omitted cross-file dependency; inventory it and extend mappings/dependency links or the adopted scope.

Fingerprints bind the exact comparison base and relevant content, so changed inputs invalidate affected evidence. No affected features means no new review obligation; it does not reauthenticate previous reviews. Initial adoption treats all candidate features as affected; configure initial independent review for all features. The checker requires initial review regardless of the maintenance flag. It cannot authenticate the reviewer. An invalid base fails; comparing a committed candidate with itself via `--base HEAD` creates an empty comparison and cannot establish change review. CI must select the intended base/candidate and enforce its result through required checks and protected merge settings.

## Delivery triggers and generation

Default to final synchronization at task completion or PR delivery, with early mechanical drift tracking at configured task/commit/PR boundaries. Pre-edit reading still applies during development; edits, saves, Draft PRs and WIP commits do not require flow generation or semantic review. Run configured mechanical impact checks and record pending features; a stale hash is a drift signal, not a reason to invoke AI review. Pending work cannot claim synchronized delivery. Generation changes only necessary documents; validation checks the actual candidate even when no redraw is needed.

| Boundary | Required integration behavior | AI work |
| --- | --- | --- |
| Draft or WIP development | Preserve pending impact and pre-edit reading. Required CI reports synchronization pending for Drafts; it must not report a passing merge gate. | Defer generation and semantic review. |
| Non-draft PR opened/reopened, or Draft marked ready | Prepare the exact review candidate and run Maintain. | Filter impact first; verify source and generate necessary documents, then review required affected fingerprints. |
| New candidate on a ready PR, including generated docs commits | Revalidate on `synchronize`; a base/policy/dependency change also requires revalidation. | Reuse matching evidence; synchronize invalidated features and review only those requiring it. |
| Merge gate, including merge queue where used | Required CI validates the intended head, test-merge or merge-group candidate against a trusted base. Pending, failed or stale results prevent merge. | A validator must not silently generate files and declare its earlier candidate passed. |
| Project without PRs, or explicit strict per-commit policy | Prepare the intended staged candidate before commit; the optional pre-commit hook validates the index. | Generate after intended content settles, before the commit. |

These are adoption requirements for project-specific integration. The bundled checker and [hook](../assets/pre-commit) only validate; neither invokes AI. No AI runner or CI workflow is bundled. An adopted agent performs delivery preparation automatically within its authorized task; the user need not type a separate Maintain command. An unattended ready event requires a configured runner. Until it is installed and exercised, report automatic generation incomplete and have the preparing agent perform synchronization. Do not claim that installing this skill activates GitHub events.

Record the selected boundary, exact workflow/hook paths, runner command, allowed output paths and base/candidate policy in `AGENTS.md` and `docs/flows/README.md`. A PR-delivery policy must not newly install the bundled strict hook as a mandatory WIP gate. Preserve existing project hooks and requirements; resolve conflicting policy explicitly. The checker has no WIP-message detection or draft-aware bypass.

For GitHub integration, handle ready non-draft `opened`/`reopened`, `ready_for_review` and subsequent `synchronize` events. Revalidation must also cover target-base updates and `merge_group` when using a merge queue. A Draft skip is pending delivery, not evidence of synchronization. Scope filtering must not leave the required merge gate absent or falsely successful. See the [official event definitions](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) (consulted 2026-10-23).

Pin the base and candidate before generation. Keep generation outputs in the PR and revalidate the resulting candidate; preserve human approval requirements. Review fingerprints bind the exact base, so local `HEAD` evidence may need rebuilding for the PR base. Never copy a local `--base HEAD` command into committed CI checkout without defining the comparison: comparing the candidate to itself misses the change.

For partial staging, isolate the intended index contents before generation. `snapshot` reads the worktree and rejects `--staged`; running it on unrelated unstaged experiments produces the wrong fingerprints. Return only authorized documentation/evidence patches, preserve existing edits, and recheck candidate identity before applying results. Never stage unrelated code with `git add -A` as a synchronization shortcut.

A runner needs a noninteractive model command, timeout/failure handling and duplicate-run protection. Reuse valid feature evidence on retries; generated outputs must not cause an endless generation loop. Missing generation credentials can leave synchronization incomplete. Missing required review leaves independent assurance incomplete; report source synchronization separately. Use a safe patch handoff for untrusted forks; do not execute untrusted PR code with privileged workflow credentials. Verify bot-generated commits receive the required checks and reviews before claiming completion. Post-commit or post-merge generation cannot guarantee that the original delivered candidate contains synchronized documents.

Apply the same shared [review allowance](reviewer-prompt.md#correction-and-material-recovery) to unattended dispatch. Record a request identity at the first ready event or explicit user delivery request. Agent/runner commits for that task, retries and base revalidation retain its identity and budgets, regardless of push credentials. Start another request only for a recorded new user task or explicit user rerun; commit authors and event actors alone do not establish that boundary. Persist identity and per-feature attempts in existing runner/task evidence before task-owned pushes so subsequent jobs can retrieve them. If that state is unavailable, stop automatic dispatch and report automation incomplete.

## CLI and staged hook

Python 3.10+ and Git are required. Native Python and file modes use only the standard library. Cross-language AST mode requires the pinned optional packages:

```bash
python3 -m venv .venv-flow-docs
.venv-flow-docs/bin/python -m pip install -r tools/flow-docs/requirements-ast.txt
```

Use that environment's Python to run the checker, including CI/hooks; Windows uses its `Scripts/python.exe`. Install dependencies during setup, not implicitly while analyzing source. Copy the complete skill `scripts/` directory to `tools/flow-docs/`; its sibling adapter and dependency pins are needed for cross-language mode.

Arguments follow the subcommand:

```bash
python3 tools/flow-docs/flow_checker.py snapshot --root .
python3 tools/flow-docs/flow_checker.py pin-base --root . --base <fetched-PR-base-SHA> --default-branch main
python3 tools/flow-docs/flow_checker.py fingerprint --root . --pinned-base --feature job.run
python3 tools/flow-docs/flow_checker.py check --root . --pinned-base
python3 tools/flow-docs/flow_checker.py check --root . --pinned-base --staged
python3 tools/flow-docs/flow_checker.py explain --root . --base <trusted-base> --staged
python3 tools/flow-docs/flow_checker.py packet --root . --base <trusted-base> --staged --feature job.run
```

`explain` recomputes stale candidate records in memory and lists their paths in `stale_sources`. Never import a provisional fingerprint. The base, inventory, mappings and diagrams remain strict. Refresh the isolated candidate with `snapshot` and stage intended updates before final staged validation. The report returns all affected
features, fingerprints and missing/invalid review declarations in one JSON result.
Its exit zero means the report was produced, not that reviews passed. `required_review_features` lists affected features absent from the base or required by candidate or base policy; `missing_review_evidence` covers that set only. Optional features remain in `affected_features` and `fingerprints`. `check`
still fails for any required missing or invalid review.

`packet` validates the candidate, then returns direct feature inputs from the
union of base/candidate mappings, flow paths and local policy inputs. Each bound
version has SHA-256 and line count; null means it is not bound in that version,
not a claim that the file is absent on disk. Symbol names preserve direct module
context navigation. Dependency entries name changed boundaries, paths and current
fingerprints; request their own packet when more implementation context is needed.
Only changed global policy inputs are listed, with scope/limit changes separate.
The packet omits raw file bodies, unrelated diff and archived reviews. It is
navigation, not a complete call graph or semantic approval; provide relevant raw
diff and actual test/CI execution evidence alongside it.

`fingerprint` prints a SHA-256 hex value. `check` exits `0` on mechanical success and `1` on validation failure, naming the missing action. Missing bases, invalid schema, unsupported inputs and unavailable tools fail visibly. A baseline with no manifest in the existing base treats candidate features as newly adopted; a nonexistent Git base is not silently accepted.

Worktree and staged validation are different snapshots. `--staged` reads the Git index, so unstaged fixes cannot make a bad commit pass. `snapshot --staged` is rejected; snapshot updates the worktree only, and the operator must stage intended results. Do not mix worktree review fingerprints with staged checks.

For an explicit strict per-commit policy, the [pre-commit template](../assets/pre-commit) expects a project-owned checker at `tools/flow-docs/flow_checker.py`. Copy the complete scripts directory there and adapt the hook to the project's existing hook manager or `core.hooksPath`. Set `FLOW_DOCS_PYTHON` to the parser environment's interpreter when using optional AST dependencies; otherwise the hook uses `python3`. Preserve existing hooks; do not overwrite them or change global Git configuration. A local pre-commit hook can be bypassed, so CI must run the same checker against the actual candidate with a trusted base. Keep protected review for checker, workflow and scope-policy changes.

The strict hook uses `--pinned-base`. Before its first commit, pin the actual PR
comparison SHA after fetching the default branch. The private Git-worktree receipt
binds that full SHA to the current branch and verifies ancestry in both the
candidate and the fetched default-branch history. Missing, unsafe or other-branch
receipts fail closed. Refresh the pin explicitly if the actual PR base changes;
CI continues to supply its trusted event base independently. This aligns local
and PR fingerprints without weakening the review gate or changing explicit
`--base` callers. All-zero first-push bases require `--default-branch`; the checker
fetches that validated origin ref and uses its merge-base with HEAD.

Receipt owner/mode checks apply on POSIX. Platforms without the POSIX UID API,
including native Windows Python, retain regular-file, symlink, branch and ancestry
checks; portable stat bits do not establish NTFS ACL security. CI's independently
supplied trusted base remains required on every platform.

## Tested language adapters

The optional backend uses the pinned [Tree-sitter language pack 0.13.0 API](https://github.com/Goldziher/tree-sitter-language-pack/blob/v0.13.0/README.md), verified against installed grammars. Grammar availability alone does not establish symbol-adapter coverage. The current fixture scope is:

| `language` | Example computed symbol | Boundary |
| --- | --- | --- |
| `javascript`, `typescript`, `tsx` | `login`, `CartProvider`, `Cart.method` | Named functions, arrow/function-valued variables, class methods; JSX/template literals preserved |
| `go` | `Login`, `*OrderService.Cancel` | Receiver-qualified methods and functions |
| `rust` | `Order::cancel`, `Trait for Order::cancel` | Functions, impl/trait/module scopes |
| `java`, `csharp` | `OrderService.createOrder` | Named methods/constructors; duplicate overloaded names require explicit file fallback |
| `c`, `cpp` | `run`, `app::Order::cancel` | Function declarators and namespace/class scopes |
| `gdscript` | `run`, `Worker.run` | Named functions/class scopes |
| `sql` | `table.orders` | Supported grammar's `CREATE TABLE` blocks; other statements remain conservative context |
| `prisma` | `model.Order` | Model blocks; other constructs remain conservative context |
| `json` | `/database`, `/a~1b` | Root object keys as escaped JSON Pointers; nested values belong to their root key |

Python's built-in AST remains available through `kind: "python"`. Other languages or constructs can always be registered with `kind: "file"`. Selected AST mode fails on a missing parser, unsupported language, parse error, duplicate symbol or no supported symbols; it never silently downgrades. Context-only native Python files also require `kind: "file"`.

Tree-sitter normalizes syntax, not language runtime semantics. Retain explicit cross-feature dependencies for frontend/API/schema relationships, build flags and code generation. Unsupported dynamic behavior, overloads and uncertain dependencies require conservative file mode or a tested project-specific adapter. Updating parser/adaptor versions is a policy change needing revalidation.

[Git's function-range history](https://git-scm.com/docs/git-log) can assist investigation. Regex hunk context cannot replace syntax-aware hashes, complete symbol inventory or dependency analysis; it is not an automatic semantic backend here.

## Headless diagram validation

The portable parser intentionally accepts a small diagram subset. It fails unsupported constructs rather than treating a partial parse as validation. Use the project's native parser when adopting richer syntax.

Mermaid supports a `flowchart TD` or `flowchart LR` header, one explicitly named node per line, `A["label"]`/`A{"label"}` definitions, and `A --> B`/`A -->|condition| B` edges. Comments use `%%`. For example:

```mermaid
flowchart TD
A["Run job"]
B["Return result"]
A --> B
```

PlantUML supports an `@startuml`/`@enduml` named-state graph, `state "label" as A` definitions and `A --> B : condition` edges. This is not a full PlantUML activity/state grammar. Keep labels and node IDs within the parser's accepted syntax; malformed or unsupported input fails.

The default limits are 25 nodes and branch depth 8, configurable through `limits`; supported node budgets are 1 through 1000. Branch depth is the longest weighted path through strongly connected components, counting branching components. Collapsing loops makes this metric finite; it is a complexity proxy, not a proof of readability. Render and inspect when tooling exists. In headless environments, report structural/complexity results and `visual verification: pending` separately.

Committed thumbnails/overview images must still be regenerated with the project's toolchain. The portable checker cannot prove arbitrary derived images match a diagram. Use project-specific reproducibility checks in CI, or report derived-view validation incomplete.

For interactions that benefit from `sequenceDiagram`, subgraphs or richer notation, retain the supported flowchart as the manifest's checked `flow`. Link supplementary diagrams from the feature's existing documentation and review them together. They are outside portable syntax validation. Include a supplementary source in the owning feature’s `policy_inputs` when its changes must invalidate that feature; use global policy only when all features really depend on it. A project-specific validator needs its own tested integration; the bundled checker has no plug-in diagram-parser interface.

## Agent review records

For features requiring review, dispatch [the independent reviewer prompt](reviewer-prompt.md) when a fresh-subagent facility is available. After initial review, ordinary source-verified maintenance with explicit `requires_review: false` needs no second agent. Provide raw source/dependencies in addition to diff and flows; those alone may omit critical context. Retain required human approvals where repository policy specifies them.

Save the reviewer response at the review-evidence path specified in the [project-file layout](#project-file-layout). Each manifest review entry contains `feature`, `fingerprint`, `reviewer`, `verdict: "pass"` and `evidence` pointing to that exact file. The file must identify the same feature, fingerprint, reviewer and passing verdict, with empty `findings`, a nonempty `evidence` array of nonblank strings and a `limitations` array of nonblank strings (possibly empty). Use exactly `docs/flow-evidence/reviews/<feature>/<fingerprint>.json`. Verify independent identity through trusted project controls before import. A reviewer name cannot establish independence. A failed/incomplete response or stale fingerprint is rejected.

Follow [review preparation](reviewer-prompt.md#review-preparation) for versioned material and full-feature responsibility. Partial passes cannot establish a feature review. Required unread/truncated material leaves review incomplete; raw attempts and recovery counts belong in existing task evidence. The checker validates declarations, not actual read coverage or retry counts.

These fields form a structured declaration, not an authenticated or cryptographic signature. A malicious author can fabricate JSON. Where authenticity matters, the repository's protected review/check integration must establish it independently. If subagents are unavailable, report independent review incomplete and continue unrelated safe work. Never replace a required result with an author's self-approval.

## Agent entrypoint discovery

Keep the shared synchronization rule in root `AGENTS.md`; compatibility entrypoints import it. Preserve unrelated and local-only instructions. Before installing a pointer, check the actual working directory, ancestor and nested instruction scopes, effective settings and tool version.

| Observed situation | Action | Acceptance evidence |
| --- | --- | --- |
| Claude Code directly loads the intended `AGENTS.md` | Do not create `CLAUDE.md` | Confirm the file and gate in the actual session's loaded instructions. |
| Root `CLAUDE.md` exists and does not import the rule | Preserve its content; add `@AGENTS.md` outside a code block | Confirm the import resolves and the gate loads. |
| `.claude/CLAUDE.md` is the existing entrypoint | Preserve it; use `@../AGENTS.md` | Confirm resolution relative to that file, not the shell's working directory. |
| `CLAUDE.local.md` or an ancestor instruction file changes discovery | Preserve it; verify a working import or effective simultaneous-loading setting | Check the actual session again; do not blindly modify ancestor files or global settings. |
| Direct support is unavailable or discovery remains unconfirmed | Use a minimal `CLAUDE.md` import fallback when needed, retaining one shared rule | Until the actual session is observed, report discovery unverified. |
| Another tool or a nested instruction scope is used | Verify its own discovery/import mechanism and effective rule | Do not assume root `AGENTS.md` is automatically loaded everywhere. |

The [Claude Code memory documentation](https://code.claude.com/docs/en/memory#agents-md), checked 2026-10-23, documents direct support from v2.1.277 with session exceptions. By default, a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory or an ancestor selects Claude instructions instead. User `~/.claude/CLAUDE.md` and managed instructions do not cause that switch. Preserve local preferences and explain this risk rather than forbidding `CLAUDE.local.md`.

Exceptions include disabled built-in support and some first sessions after upgrading from v2.1.276 or earlier; before v2.1.281, some Bedrock/telemetry-disabled sessions also lack direct support. The `instructionFiles` value `claude-md-and-agents-md` can load both instruction types. Its file-based configuration is accepted from user, `--settings` or managed settings, not project/local settings. Recheck current documentation and the effective session before changing settings.

Use `/memory` or `/context` to inspect loaded files on supporting versions; directly loaded `AGENTS.md` is not listed before v2.1.280. Direct loading does not fire `InstructionsLoaded`, so that hook's absence is not proof of a missing rule. Instruction loading establishes availability; observing required document reads before the first dependent edit is a separate acceptance case. Neither establishes comprehension. This package has no pre-edit blocking hook.

## Adoption inventory and staged rollout

Use the [project-file layout](#project-file-layout): the flow index records actual document paths/owners and links existing authoritative material. Requirements and contracts own expected behavior, architecture documents own responsibilities, and feature flows own branches/interactions and source navigation. Source inspection supplies evidence of implemented behavior. Resolve a conflict with the relevant owner; do not automatically rewrite an intended contract to match a defect or copy competing authoritative descriptions.

Inventory a core end-to-end feature with the following dependency checklist before narrowing the initial scope:

- Public entrypoints, HTTP routes, factories, callbacks, plugins and dynamic dispatch.
- Frontend/API/schema relationships, shared services, subprocesses and cross-language boundaries.
- Imports/globals, configuration, templates/static inputs, build flags and generated-code inputs that affect behavior.
- External APIs, remote configuration and floating dependencies requiring runtime evidence.

Use existing source-discovery or call-graph tools to find candidates, then verify them against source. Record the consuming feature's explicit `depends_on` links to shared features. When a relationship is uncertain, inspect and extend mappings/dependency links or the scope; file mode alone cannot discover cross-file dependencies.

For a mixed-language project, choose modes explicitly before running `snapshot`:

| Source example | Initial source record | Boundary |
| --- | --- | --- |
| `src/download.py` | `{"path":"src/download.py","kind":"python"}` | Built-in AST; map all discovered symbols. |
| `src/client.cjs` | `{"path":"src/client.cjs","kind":"tree-sitter","language":"javascript"}` | Optional pinned parser; the same adapter supports `.js` inputs. |
| `native/download.rs` | `{"path":"native/download.rs","kind":"tree-sitter","language":"rust"}` | Optional pinned parser with qualified symbols. |
| `web/download.html`, CSS, Dockerfile or YAML | One explicit `{"path":"web/download.html","kind":"file"}` record per real path | Byte-sensitive fallback; these formats have no bundled symbol adapter. |

These are source-record fragments, not a complete manifest. Missing parsers do not silently downgrade: explicitly choose file mode if appropriate. Use the computed symbol inventory, map each checked flow node, and include tests/checker/parser/instruction policy inputs as required by the [manifest contract](#manifest-version-1).

For example, first adopt `download.run` together with its `network.fetch` dependency, UI/native entrypoints and required configuration, even when they live in different directories. Map their sources and flows, run `snapshot`, obtain initial reviews, record subsequent risk-based review policy and check against a real existing base. List unrelated features outside `scope.include` and unresolved areas as coverage gaps; only the adopted scope can be called covered. Expand through another reviewed scope/mapping change. Excluding an unknown dependency from an already adopted feature cannot turn incomplete coverage into a pass claim.

## Runtime evidence template

Use existing CI/runtime evidence when it records the required inputs, command, result and cleanup. Create a separate scenario record only for required external behavior not already evidenced. Otherwise mark it unverified instead of inventing an execution.

When a separate record is needed, save this Markdown record at the per-feature runtime scenario path in the [project-file layout](#project-file-layout) and provide that exact path to the reviewer. Preserve supporting artifacts in the adjacent scenario directory. It is separate from the required reviewer JSON and does not create approval. Fill it from an executed scenario; otherwise mark the scenario unverified.

```markdown
### Runtime evidence: <feature / scenario>
- Base: <full comparison commit>
- Candidate: <commit, or worktree/staged identity plus relevant input hashes>
- Environment: <application/runtime versions and configuration identity>
- External dependency: <service/API and version, or observation timestamp>
- Preflight: <environment/service readiness checks and observed results>
- Operation and inputs: <reproducible steps / fixture identity>
- Expected behavior: <owning requirement or contract reference>
- Actual behavior: <observed result, including errors/recovery when relevant>
- Side effects and cleanup: <state changes, cleanup result and residual state>
- Evidence: <test command/result, logs, trace or screenshot paths>
- Evidence retention: <artifact locations that survive temporary-environment cleanup>
- Failure classification: <documentation mismatch, verification gap, behavior regression, none or unverified; supporting evidence>
- Limitations: <not-run branches, unavailable services or unknown versions>
```

Classify failures from evidence: a stale description, insufficient verification, or implemented behavior violating its requirement. A verification gap leaves behavior unverified; it does not justify weakening the contract or declaring a product regression. Preserve logs/artifacts outside disposable environments before cleanup.

## Completion report

Record adoption once in durable evidence using the [project layout](#project-file-layout). During maintenance link existing PR/task/CI evidence instead of creating another report. Begin with an artifact table containing exact path, purpose, created/reused/missing/not-applicable status and verification evidence for every required/conditional artifact. Explain any explicitly required path overrides. Then use separate gate statuses such as `passed`, `failed`, `incomplete`, `not run` or `unverified`, with evidence for the exact scope and candidate. The following is a report template, not a list of completed checks:

| Gate | Required report content |
| --- | --- |
| Installation | Installed skill/tool paths and resource completeness. |
| Root rule and discovery | Rule location, actual entrypoints and session loading evidence. |
| Read-before-edit | Observed document identities and read/edit ordering; unverified without a trace. Recheck after scope expansion, delegation or resume. |
| Coverage | Adopted features/inputs, dependency inventory, exclusions and unknowns; partial or whole-project claim. |
| Delivery trigger and generation | Selected boundary, exact workflow/runner paths, tested event/candidate and result; distinguish agent preparation from unattended generation. No runner means automation incomplete. |
| Structural checker | Exact base/candidate, worktree or staged mode, command and result; no semantic-correctness claim. |
| Agent semantic review | Required-passed, required-incomplete or optional-not-run, feature fingerprints, reviewer/evidence paths and findings; structured records do not authenticate a reviewer. |
| Docs sync token usage | This delivery request's usage scope and evidence; per-phase/model input, cache creation/read and output, including failed attempts. State a measured total or partial/unknown coverage. |
| Behavior and external inputs | Test/runtime evidence, external versions or observation time, and skipped cases. |
| Visual inspection | Rendered diagrams/derived views inspected, or visual verification pending. |
| CI, human and merge requirements | Actual required check/candidate, protected review settings and required human approvals; unverified remote controls remain unverified. |

Account for synchronization, independent review, material recovery/retries and supporting preparation/validation separately. Capture native usage for each attempt before interpreting its result, including failed, malformed and timed-out calls. Preserve available counters; unknown usage is not zero. Deduplicate by request/attempt identity and include reported auxiliary models without adding cache or thinking subcounts twice.

Keep usage receipts in existing task evidence outside flow fingerprints and policy inputs. State which agents/phases were observed and which were not; label a known subtotal as partial when coverage is missing. Charge only work attributable to this docs-sync request, separating unrelated coding and measurement experiments. Shared-session usage requires reliable request boundaries; otherwise report it unknown. No extra model call is needed to estimate usage, and missing telemetry does not block synchronization or invalidate semantic approval.

## Integration follow-ups

The following capabilities are not bundled. The current adoption workflow remains usable within its declared coverage and verification boundaries.

| Capability | Disposition and reason | Before implementation |
| --- | --- | --- |
| Pre-edit blocking hook | Evaluate separately; can reduce missed reads but cannot prove understanding. Blocking only Edit/Write leaves shell and other write paths. | Define session/worktree isolation, document versions, read-set invalidation on scope/delegation/resume, and tool coverage/bypasses. |
| Automatic dependency inventory | Checklist provided; automation remains an aid, not complete-call-graph proof. | Bound supported dispatch/language patterns and require source verification for uncertain relationships. |
| Sequence/subgraph parser | Supplementary-diagram alternative provided; native parsing deferred. | Define message/node-to-source mappings, branches/loops, complexity metrics and failing syntax cases. |
| AI generation runner | Not bundled; project-specific integration follows the delivery-trigger contract. | Define model invocation, snapshot isolation, output permissions, timeouts, duplicate-run protection and failures; verify ready events and later candidate changes. |
| CI workflow template | Separate follow-up; a local `--base HEAD` command is insufficient for a committed CI candidate. | Define trusted comparison base, head/merge candidate and evidence consistency; test base updates, forks, initial adoption and workflow/checker/policy changes. Use minimal permissions and no privileged execution of untrusted code. Verify required checks/protected merge settings separately. |

## Required adoption and acceptance

For new adoption use the [root rule](#project-file-layout) with real overview/manifest/flow paths. Existing project rules remain authoritative until explicitly migrated. Preserve local-only root instructions; use a tracked policy plus a documented bootstrap for other workspaces. Check the actual agent entrypoints and nested instruction scopes instead of assuming all tools discover `AGENTS.md`.

Verify the [project-file layout](#project-file-layout) against actual files and content. The root README is navigation only. An adoption that only edits that README or omits the rule, overview, feature flows, manifest or initial adoption evidence is incomplete. Verify every applicable review/runtime/tooling artifact at its recorded path; retain existing human-facing documents at their owning locations.

Run mechanical cases through the real checker in isolated Git repositories. Verify these cases:

- Valid baseline plus fresh review passes; stale hashes, nonexistent paths/symbols and unmapped new files/functions fail.
- Cosmetic Python edits refresh raw MD5 without unrelated semantic-review churn; one changed function does not invalidate an unrelated function's feature.
- Globals/imports and shared/dependent features receive conservative impact; base mappings prevent deleted records from hiding responsibility.
- Rehash-only changes without current required review fail when semantics changed; stale, failed or incomplete required review artifacts fail. Explicit optional review still enforces source integrity and mappings; relaxing a strict base requires review.
- Staged content is checked instead of unstaged fixes; missing bases and unsupported syntax do not silently succeed.
- Invalid graph references, excessive nodes/branch depth and unsafe paths fail; loops terminate in finite time.

Run agent-reading cases as isolated agent scenarios and inspect actual read/edit ordering; a read-set declaration alone is insufficient. Test tiny refactors, deletions, missing baselines, new capabilities, delegated work and expanded scope. Preserve project-specific image/production validation requirements when installing or modifying CI; unexecuted requirements remain incomplete.

Also test large-input truncation and bounded recovery, configured cost caps without fingerprint resets, progress-based recovery and no-progress stopping, partial passes, changing candidates and repeated delivery preparation. Keep scenario results outside the installed skill.

Report installed skill, root reading rule, source coverage, structural checker, agent review, visual inspection, required CI and remote merge enforcement separately. No individual result proves the entire workflow correct.
