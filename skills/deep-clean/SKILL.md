---
name: deep-clean
description: Run a comprehensive codebase quality pass using 8 parallel subagents, each specialized for one cleanup dimension (DRY, type consolidation, dead code, circular deps, weak types, defensive programming, legacy code, AI slop). Use when the user wants to improve code quality broadly, clean up a codebase, or do a deep refactor pass.
---

# Deep Clean

The user wants a comprehensive quality pass on the codebase. This is a complex, multi-dimensional task. Spawn **8 subagents in parallel** — one message, 8 Agent tool calls — each owning exactly one cleanup dimension.

Each subagent must:
1. Do **detailed research** on its assigned dimension across the codebase and relevant package boundaries (including linked workspace packages and generated types).
2. Write a **critical assessment** of the current state, with concrete recommendations separated into "high confidence" and "needs human judgment".
3. Implement **all high-confidence recommendations**. Skip anything ambiguous and report it back — never guess.
4. Verify nothing broke: run typecheck / lint / tests in its scope before reporting done.

Launch all 8 in a single message so they run concurrently. Use `subagent_type: general-purpose` unless a more specialized agent type is a clearly better fit (e.g. `code-simplifier` for agent 8).

## The 8 subagents

### 1. Deduplicate & DRY
Find duplicated logic, near-duplicate functions, copy-pasted blocks, and parallel implementations of the same concept. Consolidate where it genuinely reduces complexity. **Do not** create premature abstractions — three similar lines is better than a bad abstraction. Only consolidate when the duplication is real and the abstraction is obvious.

### 2. Type consolidation
Find all type definitions across the codebase. Identify types that are redefined, near-duplicates, or should live in a shared package/module. Consolidate shared types into the correct shared location (e.g. `packages/shared`, `types/`, or project convention). Derive types from schemas where possible (Drizzle `$inferSelect`, `z.infer`, `Pick<>`, `ReturnType<>`) instead of hand-written mirrors.

### 3. Unused code removal
Use `knip` (TS/JS) or language equivalent (`ts-prune`, `depcheck`, `vulture` for Python, `deadcode` / `staticcheck` for Go, etc.) to find unused files, exports, dependencies, and types. For each finding, **grep the codebase to confirm it's truly unreferenced** — watch for dynamic imports, string references, CLI entry points, framework-convention files, and monorepo cross-package usage. Remove only confirmed-dead code.

### 4. Circular dependencies
Use `madge --circular` (or language equivalent: `pycycle`, `go-cyclo`, etc.) to detect circular dependency chains. Untangle them by extracting shared types/constants to a leaf module, inverting dependencies, or splitting modules along the real boundary. Re-run the tool to verify the cycle is gone.

### 5. Weak types
Find all `any`, bare `unknown` (without narrowing), `object`, `{}`, non-null assertions (`!`), and `as` casts — plus language equivalents (`interface{}` in Go, `dynamic` in Dart, `Any` in Kotlin, etc.). For each: research the actual shape by reading callers, callees, library types, and related packages. Replace with strong types derived from the source of truth (schema, API response type, library types). Never silence with a widening cast. If a type genuinely cannot be known at compile time, use `unknown` + a Zod parse (or equivalent runtime validator) at the boundary.

### 6. Defensive programming removal
Find all `try/catch`, `.catch()`, optional chaining used to mask errors, fallback values, and similar defensive patterns. Keep only those that:
- Handle **unsanitized external input** (user input, network responses, file I/O).
- Handle a **specific known failure mode** with a clear comment explaining the reason.
- Sit at a genuine **trust boundary**.

Remove the rest. Errors should propagate. No silent fallbacks, no error hiding, no try/catch wrapping internal code that can't actually fail. Where you keep a catch, make sure the handling is explicit (re-throw with context, return a typed error, or log-and-abort) rather than swallowing.

### 7. Deprecated / legacy / fallback code
Find code marked deprecated, labeled legacy, or clearly a fallback for removed functionality. Find branches that exist only for migration paths that have already completed, feature flags that have fully rolled out, or "v1 vs v2" forks where v1 is dead. Remove them. Make every code path clean, concise, and singular.

### 8. AI slop & unhelpful comments
Find AI-generated slop: comments that describe *what* the code does rather than *why*, in-motion comments (`// TODO: remove this later`, `// previously used X, now uses Y`, `// added for the Z flow`), stub functions with no real implementation, LARP (pretend code that doesn't actually work), ceremonial boilerplate, and redundant docstrings. Remove them. For comments that explain **why** something non-obvious was done, keep them — but rewrite them concisely for a new reader if they're verbose. Consider using the `code-simplifier` subagent type for this one.

## Orchestration rules

- **Parallel**: all 8 in a single message. Don't sequence them.
- **Scoped**: each subagent owns its dimension and stays in its lane. If subagent 5 (weak types) notices duplication, it notes it for subagent 1 — it doesn't fix it.
- **High-confidence only**: each subagent must distinguish confident changes (apply) from ambiguous ones (report). A missed borderline change is cheaper than a wrong applied change.
- **Per-subagent verification**: each must run typecheck / lint / tests within its scope before reporting done. If verification fails, the subagent fixes it or reverts — it does not report success on broken code.
- **Final report**: after all 8 return, produce a consolidated summary of what changed, what was deferred for human judgment, and any cross-cutting findings that need follow-up.

## Subagent prompt template

Brief each subagent like a colleague walking in cold. Include:
- The specific dimension they own (one of the 8 above, verbatim).
- Repo root and relevant package / language layout (pull from project `CLAUDE.md` or equivalent).
- Any project-specific coding rules from `CLAUDE.md` that affect their dimension (e.g. "no `as` casts", "derive types from schemas").
- Explicit instruction to research → assess → implement high-confidence changes → verify.
- Instruction to stay in their lane and report out-of-scope findings rather than fixing them.
- Instruction **not** to mark done without running typecheck / lint / tests and confirming nothing broke.
