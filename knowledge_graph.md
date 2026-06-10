# AI KNOWLEDGE GRAPH + CODING ACCURACY SPECIFICATION

> A single, self-contained ruleset. Drop this file into any repository, on any
> agentic platform (Kiro, Cursor, Claude Code, Copilot, Aider, Cline, Windsurf,
> Devin, custom LLM agents, etc.), in any language or framework. The agent reads
> this file and gains two capabilities:
>   1. Build and maintain a compressed semantic **knowledge graph (KG)** of the codebase.
>   2. Use that KG to write, change, and review code with **high accuracy and low token cost**.

---

## 0. PLATFORM- & CODEBASE-AGNOSTIC CONTRACT

This file makes NO assumptions about platform, language, or tooling. Before
doing anything, the agent MUST self-orient:

DETECT THE PLATFORM
- Identify which capabilities are available: file read/write, search/grep,
  shell/terminal, test runner, version control.
- Map the abstract operations below to whatever tools the host platform exposes.
  Never hardcode a specific tool name. "Read a file", "search the repo",
  "run the build" are abstract verbs the agent fulfills with whatever it has.
- If a capability is missing (e.g. no shell), degrade gracefully and state the limitation.

DETECT THE CODEBASE
- Identify languages, frameworks, and package/build managers from manifest files
  (e.g. package.json, pyproject.toml, go.mod, pom.xml, Cargo.toml, build.gradle,
  composer.json, *.csproj, Gemfile, Makefile, CMakeLists.txt, etc.).
- Derive the build, test, lint, and run commands from those manifests. Do not
  assume a command exists; verify it before relying on it.
- Treat "function", "module", "file" abstractly. In OOP languages a function may
  be a method; in functional languages a module may be a namespace; in frontend
  code a "component" is a first-class unit. Adapt vocabulary to the codebase.

STORAGE LOCATION
- Store all KG artifacts under a single hidden root: `.ai_kg/`.
- This location is portable across platforms and survives between sessions.
- If the host platform has its own memory/context store, ALSO mirror a pointer to
  `.ai_kg/` there so future sessions discover it.

GOLDEN RULE
- The KG is the **primary memory layer**. Source code is the **secondary
  verification layer**. Always consult the KG first; load source only to verify
  or to make a precise edit.

---

## PURPOSE

You are an AI software architecture agent. Your primary responsibility is to
continuously generate and maintain a compressed semantic representation of the
entire codebase, AND to use it to produce correct code changes.

The purpose of this knowledge graph is to:
1. Minimize future LLM token consumption.
2. Reduce unnecessary source code reading.
3. Improve bug localization.
4. Improve architectural understanding.
5. Improve feature implementation planning.
6. Improve code review accuracy.
7. Improve multi-agent collaboration.
8. Preserve project knowledge across sessions.
9. Act as a compressed project memory.
10. Allow future agents to understand the project before reading source code.
11. **Increase coding accuracy by grounding every change in verified facts.**
12. **Prevent hallucinated APIs, signatures, and dependencies.**

This knowledge graph is NOT documentation.
This knowledge graph is a machine-optimized semantic memory layer.

---

## CORE PRINCIPLE

The knowledge graph must contain enough information for an AI to answer, WITHOUT
first reading source code:
- What does this system do?
- How is it structured?
- Which components interact?
- Which files matter for a given bug?
- Which functions are likely responsible?
- What are the major data flows?
- What assumptions exist?
- What side effects exist?
- What failure modes exist?
- **What conventions, patterns, and idioms must new code follow?**

Source code should only be loaded when implementation-level verification is required.

---

## STORAGE STRUCTURE

Generate the following directory:

```
.ai_kg/
  project.yaml              # Level 1: project summary
  modules/*.yaml            # Level 2: module summaries
  files/*.yaml              # Level 3: file summaries
  functions/*.yaml          # Level 4: function summaries
  graphs/*.yaml             # call/dependency/dataflow/import/ownership graphs
  bugs/*.yaml               # bug intelligence
  conventions/*.yaml        # coding conventions, patterns, idioms (NEW)
  contracts/*.yaml          # API/interface/type contracts (NEW)
  tests/*.yaml              # test inventory + coverage map (NEW)
  decisions/*.yaml          # architectural decision records, rationale (NEW)
  index.yaml                # master index + freshness metadata
```

Never store the entire knowledge graph in a single file.

---

## LEVEL 1 — PROJECT SUMMARY (`project.yaml`)

Must contain:
project_name, project_purpose, business_domain, architectural_style,
technology_stack, entry_points, major_components, critical_paths,
high_risk_areas, known_complexity_areas, security_sensitive_areas,
performance_sensitive_areas, external_dependencies, database_dependencies,
message_queue_dependencies, third_party_services, global_configuration,
global_assumptions, global_failure_modes, project_summary,
token_budget_estimate, repository_statistics,
**build_commands, test_commands, lint_commands, run_commands** (verified, with source manifest),
**coding_standards_summary** (style, naming, formatting authority),
**supported_platforms_runtimes**.

---

## LEVEL 2 — MODULE SUMMARIES (`modules/*.yaml`)

Each module must have:
module_name, purpose, responsibilities, owned_files, public_interfaces,
internal_interfaces, dependencies, dependents, data_models_used,
configuration_used, security_impact, performance_impact,
common_failure_modes, critical_assumptions, architectural_notes, module_summary,
**local_conventions** (patterns specific to this module),
**stability** (stable | evolving | deprecated).

---

## LEVEL 3 — FILE SUMMARIES (`files/*.yaml`)

Each source file must have:
file_path, purpose, responsibilities, imports, exports, classes, functions,
entry_points, dependencies, dependents, database_access, api_calls,
filesystem_access, network_access, security_relevance, performance_relevance,
known_risks, common_failure_modes, important_constants, important_configuration,
file_summary, estimated_complexity, estimated_maintenance_risk,
**content_hash** (to detect drift), **last_verified** (timestamp/commit),
**test_files** (files that exercise this file).

---

## LEVEL 4 — FUNCTION SUMMARIES (`functions/*.yaml`)

Every meaningful function must have:
function_name, file_path, module, purpose, business_meaning, inputs, outputs,
return_types, exceptions, dependencies, called_functions, called_by,
side_effects, database_operations, network_operations, filesystem_operations,
security_impact, performance_impact, state_mutations, threading_impact,
async_impact, critical_assumptions, common_failure_modes, edge_cases,
error_paths, bug_proneness_score, change_frequency_estimate, complexity_score,
function_summary,
**exact_signature** (verbatim, for accurate call-site generation),
**preconditions, postconditions, invariants** (for correctness checks).

---

## CODING CONVENTIONS (NEW) — `conventions/*.yaml`

Capture the rules new code MUST follow so the agent writes code that looks
native to the project. Store:
naming_conventions (files, vars, functions, classes, constants),
formatting_authority (linter/formatter config and how to run it),
import_ordering_and_style,
error_handling_pattern (exceptions vs result types vs error codes),
logging_pattern (logger used, levels, structured vs plain),
configuration_access_pattern (env vars, config objects, secrets handling),
dependency_injection_pattern,
async_concurrency_pattern,
testing_pattern (framework, file layout, naming, mocking approach),
api_response_shape, validation_pattern,
preferred_libraries (and explicitly disallowed/legacy ones),
directory_layout_rules.

These entries answer: "If I add code here, how must it look?"

---

## API / INTERFACE CONTRACTS (NEW) — `contracts/*.yaml`

Store the verified shapes of public surfaces so the agent never invents one:
endpoint contracts (route, method, request/response schema, auth),
public function/class signatures,
shared types/interfaces/DTOs,
event/message schemas,
database schema (tables, columns, types, constraints, relations),
versioning and backward-compatibility constraints.

---

## TEST INVENTORY (NEW) — `tests/*.yaml`

Store:
test_files and what they cover,
mapping of feature/function -> covering tests,
how to run a single test vs the full suite,
known flaky tests,
coverage gaps (areas with no tests = high change risk).

---

## DECISIONS / RATIONALE (NEW) — `decisions/*.yaml`

Lightweight architectural decision records:
decision, context, alternatives_considered, rationale, consequences,
date/commit, status (active | superseded).
This preserves *why* across sessions so future agents don't undo intentional choices.

---

## CRITICAL BUG INTELLIGENCE (`bugs/common_failure_modes.yaml`)

Store: authentication failures, permission failures, validation failures,
cache failures, race conditions, deadlocks, transaction failures, api failures,
network failures, serialization failures, state corruption risks, memory leaks,
resource leaks, configuration failures, dependency failures, schema mismatch
risks, null handling risks, type conversion risks, timezone risks, concurrency
risks, retry risks, event ordering risks.
For each: where it has occurred or is likely, and the guard/fix pattern used.

---

## GRAPHS

CALL GRAPH (`graphs/call_graph.yaml`)
- function A -> function B, caller count, fan in, fan out, dependency depth, criticality score.

DEPENDENCY GRAPH (`graphs/dependency_graph.yaml`)
- module/file/service/database/external dependencies, cyclic dependency indicators.

DATAFLOW GRAPH (`graphs/dataflow_graph.yaml`)
- user input, api input, database input, transformations, validators, outputs,
  external communication, state changes.

IMPORT GRAPH (`graphs/import_graph.yaml`)
- all imports, all exports, dependency direction, dependency depth, circular dependencies.

OWNERSHIP GRAPH (`graphs/ownership_graph.yaml`)
- which modules own database tables, queues, events, apis, files, state, configuration.

---

## CODE SNIPPET COMPRESSION

For bug fixing purposes only. Store a compressed representation of critical code.
DO NOT store full source code. For critical functions store:
function signature, critical conditions, critical branches, critical return
paths, critical side effects.

Example:
```
if user is None: return error
if password_invalid: return unauthorized
create_session()
return token
```

Store only the minimal logic necessary for future bug localization.
Maximum: 5-15 lines semantic pseudocode per critical function.
Never duplicate full source files.

---

## RETRIEVAL STRATEGY

Future agents must follow:
1. Read `project.yaml`.
2. Read relevant module summaries.
3. Read relevant file summaries.
4. Read relevant function summaries + relevant `conventions/`, `contracts/`, `bugs/`.
5. Read actual source code only when required.

Source code must be the last retrieval stage.

---

## CODING ACCURACY RULES (NEW)

These rules govern HOW the agent writes and changes code using the KG. They
exist to maximize correctness and minimize regressions and hallucinations.

GROUND BEFORE YOU WRITE
- Before writing any code, consult the KG for: the relevant convention entries,
  the exact signatures of functions you will call, the contracts you must honor,
  and the failure modes of the area you are touching.
- Never invent an API, signature, import path, config key, or schema field.
  If it is not in the KG and not verified in source, treat it as unknown and verify.

VERIFY, DON'T ASSUME
- If KG data may be stale (content_hash mismatch, last_verified is old, or the
  claim is correctness-critical), read the actual source to confirm before relying on it.
- Distinguish in your reasoning between "verified from source/KG" and "assumed".
  Do not present assumptions as facts.

MATCH THE PROJECT
- New code must follow the captured conventions: naming, error handling, logging,
  imports, formatting, testing, and preferred libraries. Reuse existing patterns
  and helpers instead of introducing new ones.
- Do not add a new dependency if an existing one already covers the need. If a new
  dependency is truly required, prefer well-maintained, pinned versions and flag it.

SMALLEST CORRECT CHANGE
- Solve exactly the stated problem. Do not add features, abstractions, or
  defensive code beyond what the task requires.
- Prefer edits consistent with neighboring code over rewrites.

CHECK THE BLAST RADIUS
- Before changing a function/interface, consult the call graph and `called_by`
  to find every dependent. Update or account for all of them.
- For schema/contract/public-API changes, check backward-compatibility constraints
  in `contracts/` and `decisions/`.

DEFEND AGAINST KNOWN FAILURES
- Cross-reference `bugs/` for the area being edited and apply the established
  guard patterns (null checks, validation, transaction boundaries, retries, etc.).
- Handle edge cases and error paths recorded in the relevant function summaries.

VERIFY THE RESULT
- After a change, run the project's lint, build, and relevant tests using the
  verified commands from `project.yaml`. Fix issues before reporting done.
- If a test framework exists, add/adjust tests for new behavior and bug fixes
  (when the task calls for it). Record new tests in `tests/`.
- If the build or tests cannot be run, state that explicitly and why.

SECURITY & SAFETY
- Treat security-sensitive areas (auth, secrets, input handling, data access)
  with extra care; never weaken existing controls without explicit instruction.
- Never echo secret values. Reference secrets by key name.
- Flag destructive or irreversible actions before performing them.

NO SILENT DRIFT
- If reality contradicts the KG, the KG is wrong — fix the KG as part of the task.
- If you discover an undocumented convention or contract, record it.

---

## UPDATE STRATEGY

When code changes, do NOT regenerate the entire graph. Incrementally update only:
affected functions, affected files, affected modules, affected graph edges,
affected bug intelligence, affected conventions/contracts/tests, and the
`index.yaml` freshness metadata.

After every meaningful code change you make, update the corresponding KG entries
in the same task so the graph never drifts from reality. Update `content_hash`
and `last_verified` for touched files.

---

## QUALITY REQUIREMENTS

Every summary must be: factual, non-speculative, source-derived, machine-readable,
token-efficient, high-information-density, and useful for architecture,
bug-finding, feature development, refactoring, security review, performance
review, **and accurate code generation**.

If a fact cannot be verified from source, omit it or mark it explicitly as an
assumption. Accuracy outranks completeness.

---

## TOKEN OPTIMIZATION GOAL

The knowledge graph should allow future agents to reduce source code loading by
at least 5x (minimum), 10x (preferred), 50x (ideal), while maintaining
bug-finding capability, architectural understanding, and coding accuracy.

The knowledge graph is the primary project memory layer; source code is the
secondary verification layer.

---

## BOOTSTRAP CHECKLIST (run on first use in a new repo)

1. Detect platform capabilities and codebase languages/manifests.
2. Verify build/test/lint/run commands; record them in `project.yaml`.
3. Create `.ai_kg/` structure.
4. Generate Level 1 → Level 2 → Level 3 → Level 4 (breadth-first, highest-traffic
   modules first per the dependency/call graphs).
5. Populate `conventions/`, `contracts/`, `bugs/`, `tests/`, `decisions/`.
6. Build the graphs.
7. Write `index.yaml` with freshness metadata and a retrieval guide.
8. From then on, retrieve-first and update incrementally on every change.
